# Pulse Agent

[![Tests](https://github.com/x-laravel/pulse-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/x-laravel/pulse-agent/actions/workflows/tests.yml)
[![PHP](https://img.shields.io/badge/PHP-8.4%2B-blue)](https://www.php.net)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE.md)

A lightweight Docker container that collects server metrics and writes them directly to your [Laravel Pulse](https://pulse.laravel.com) database — no changes needed to your existing Laravel app.

## How it works

```
┌─────────────────────────────────────────────────────────────────┐
│  pulse-agent container                                          │
│                                                                 │
│  php artisan pulse:check                                        │
│  ├── Servers recorder    → local CPU / memory / disk            │
│  └── RemoteServers recorder → SSH → remote servers              │
│                               └── server-stats.sh              │
│                                                                 │
│  Every 15s: writes to ──────────────────────► MySQL (pulse_*)   │
└─────────────────────────────────────────────────────────────────┘
                                                       ▲
                                            Laravel app reads here
                                            → Pulse dashboard
```

The agent shares the same MySQL database as your Laravel app. No additional infrastructure required.

## Requirements

- Docker & Docker Compose
- MySQL database with Pulse tables (see [laravel-pulse-md5-patch](https://github.com/weldist/laravel-pulse-md5-patch) for MySQL servers without a usable `MD5()`)
- SSH key-based access to any remote servers you want to monitor

## Setup

### 1. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:

```env
APP_KEY=base64:...            # Generate with: php artisan key:generate --show
PULSE_SERVER_NAME=my-server   # Name shown in the Pulse dashboard
PULSE_SERVER_DIRECTORIES=/    # Colon-separated list of disk paths to monitor
PULSE_SERVERS_ENABLED=true    # Set to false to monitor only the remote servers

DB_HOST=your-mysql-host
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=your-user
DB_PASSWORD=your-password
```

> `APP_KEY` must be the same across all servers writing to the same Pulse database.

### 2. Add SSH keys (optional — for remote server monitoring)

Place your private key in `.docker/ssh/`:

```bash
cp ~/.ssh/id_rsa .docker/ssh/id_rsa
chmod 600 .docker/ssh/id_rsa
```

Add the remote server's host key to `known_hosts`:

```bash
docker compose run --rm pulse-agent ssh-keyscan <host> >> .docker/ssh/known_hosts
```

### 3. Configure remote servers (optional)

Edit `.docker/servers.php`:

```php
return [
    'servers' => [
        [
            'server_name'    => 'api-server',
            'server_ssh'     => 'ssh deploy@10.0.0.5',
            'query_interval' => 15,   // seconds
            'directories'    => ['/'],
        ],
    ],
];
```

### 4. Run

```bash
docker compose up -d
```

## Testing

Unit tests:

```bash
cd src
composer install
vendor/bin/phpunit
```

Manual connectivity check (requires a running container with a real `.env`):

```bash
docker compose --profile test run --rm pulse-test
```

```
  Database  your-mysql-host
  ──────────────────────────────────────────────────
  ✓ Connection established
  │ pulse_values           12 rows
  │ pulse_entries       4,820 rows
  │ pulse_aggregates      384 rows

  Remote Servers
  ──────────────────────────────────────────────────

  api-server  ssh deploy@10.0.0.5
  ✓ SSH connected
  │ CPU     14%
  │ Memory  1,823 / 3,840 MB
  │ Disk /  18,432 / 51,200 MB
```

## Project structure

```
pulse-agent/
├── .docker/
│   ├── servers.php       ← Remote server list (mounted as volume)
│   └── ssh/              ← SSH keys (mounted as volume, not committed)
├── src/
│   ├── app/
│   │   ├── Console/Commands/PulseTest.php
│   │   └── Recorders/
│   │       ├── RemoteServers.php   ← SSH-based remote metrics recorder
│   │       └── server-stats.sh    ← Bash script piped to remote servers
│   └── config/
│       └── pulse.php
├── .env.example
├── docker-compose.yml
└── Dockerfile
```

## MySQL Without MD5()

Pulse's default migration builds `key_hash` as a generated column with `md5()`, which fails on MySQL 9.6+ without the Legacy Hashing component and on managed services such as Oracle Cloud MySQL. On these servers, run the migration from [weldist/laravel-pulse-md5-patch](https://packagist.org/packages/weldist/laravel-pulse-md5-patch) instead of Pulse's own.

## License

This package is open-sourced software licensed under the [MIT license](https://opensource.org/license/MIT).
