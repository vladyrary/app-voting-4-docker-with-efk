# Voting app on Docker Compose with EFK logging

A PHP (Laravel) polling API packaged for Docker Compose, with container logs
shipped to Elasticsearch via Fluentd and browsable in Kibana.

The application code is a third-party training app; my part is the
containerization and the logging stack: `Dockerfile`, `Dockerfile-fluentd`,
`docker-compose.yaml`, `fluentd/fluent.conf`, `nginx/default.conf`.

## Architecture

```
            :20000
client ───► nginx ──fastcgi──► voting (php-fpm) ──► mysql
                                     │
                                     └────────────► redis

  nginx, voting, mysql, redis ── fluentd log driver ──► fluentd ──► elasticsearch ◄── kibana :5601
```

- **Multi-stage build.** `composer` stage installs PHP dependencies, the final
  `php-fpm-alpine` image gets only the built app plus `pdo_mysql` and `redis`
  extensions.
- **nginx without app code.** It forwards every request to the Laravel front
  controller over FastCGI, so the code lives in one image only.
- **Logs.** App containers use Docker's `fluentd` logging driver with tag
  `docker.<container name>`. Fluentd writes them to Elasticsearch in
  `logstash-YYYY.MM.DD` indices. `fluentd-async` keeps containers starting
  even if Fluentd is not up yet.
- **Startup order.** Fluentd and Kibana wait for the Elasticsearch healthcheck.
- **Ports.** Only nginx (20000) and Kibana (5601) are exposed; Fluentd listens
  on `127.0.0.1:24224` because the Docker daemon sends logs from the host.

## Run

Requires Docker with Compose v2 and about 2 GB of free RAM for Elasticsearch.

```bash
docker compose up -d --build
docker compose exec voting php artisan migrate --force
docker compose exec voting php artisan db:seed --force

curl -i http://localhost:20000/ping                            # expect 200 OK
```

Kibana: http://localhost:5601 → Stack Management → Data views → create
`logstash-*` with time field `@timestamp`, then open Discover.

If `.env.dist` has an empty `APP_KEY`, get one with
`docker compose exec voting php artisan key:generate --show` and put it there.

Credentials in `docker-compose.yaml` are demo values for a local stand only.

## Application

### Platform
* `php >= 7.2` (served best with `FPM`)
* `MySQL` database backend
* `Redis` database backend

### Run configuration
Application entrypoint is `public/index.php`, all the requests must be marshalled here.
When running application rely on environment variables. Initial subset of variables is expected in `.env` located
in project root. `.env.dist` can be used as a blueprint. 

### Database
Application uses MySQL and Redis as storage backends.

#### Migration
```shell script
$ php artisan migrate --force
```
Rollback failed migration:
```
$ php artisan migrate:rollback --force
```

#### Seeding command
*Usually takes place upon first deployment to populate DB with initial values*
```shell script
$ php artisan db:seed --force
```

### API

* RPC `[GET] /ping` - health check endpoint must return 200 OK if service is configured
* REST resource `/polls` - polls CRUD
* RPC `[POST] /polls/{id}/vote` - to vote in defined poll
* RPC `[GET] /polls/{id}/results` - poll results
* RPC `[GET] /summary` - polls summary

### CLI

```
# Periodic collect to aggregate polls statustics which will be used in /summary API endpoint
$ php artisan polls:collect:status

# Running unit tests
$ php vendor/bin/phpunit -c phpunit.xml 
```
