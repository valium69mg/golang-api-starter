# golang-api-starter

Base template for Go REST APIs. Layered architecture (`domain` → `repository` → `service` →
`handler`), Gin for HTTP, pgx for Postgres, goose for migrations. Comes with a working `user`
slice (create-only) as a reference to copy when adding new entities.

## Prerequisites

- Go 1.25+
- Docker (for local Postgres via `docker-compose.yml`)

## Setup

```bash
cp .env.example .env
docker compose up -d
go mod tidy

# run the migration
GOOSE_DRIVER=postgres GOOSE_DBSTRING="postgres://postgres:postgres@localhost:5434/golang_api_starter?sslmode=disable" \
  go tool goose -dir migrations up

go run ./cmd/main.go
```

Server starts on `:8080` by default (override with `PORT` in `.env`).

## Try it

```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Ada Lovelace"}'
```

## Project structure

```
cmd/main.go              # wiring: config -> db pool -> repo -> service -> handler -> router
config/config.go         # env-based config, DatabaseURL()
migrations/               # goose SQL migrations
internal/user/
  domain/                # plain structs, no framework deps
  repository/            # pgxpool-backed persistence, implements the service-layer interface
  service/                # business logic, consumes a repository interface (never a pointer to it)
  handler/                # Gin handlers, request DTOs, HTTP status mapping
```

## Port choice

`docker-compose.yml` maps Postgres to host port `5434` (not the default `5432`) because a Windows
machine commonly already has something bound to `5432` — a native Postgres service, another
project's `docker-compose`, etc. Before reusing this template for a new project, run
`docker ps` (and on Windows, `netstat -ano | findstr :5432`) to check what's already taken, and
adjust the port in both `docker-compose.yml` and `.env.example` if `5434` collides too.

## Adding a new entity

Copy the `internal/user/*` folders, rename `User` to your entity, add a migration, and register
the new handler's routes in `cmd/main.go`. Keep the same rules:

- Handlers bind JSON into a request DTO, never directly into the domain struct (avoids mass
  assignment).
- The repository interface is defined in the `service` package (consumer-side), never as a
  pointer.
- Pass `context.Context` through every layer so request cancellation reaches the database driver.
