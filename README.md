# D&D Battler

A real-time, multiplayer virtual tabletop (VTT) focused on **D&D 2024** combat encounters.

A Dungeon Master (host) creates an encounter room, uploads a battle map, configures characters, and shares unique per-player invite links. Everyone viewing the board sees token movement, attacks, damage, initiative, temporary pings, and fog of war synchronized in real time.

## Features

- **Rooms & Invite Links** — Unguessable, revocable invite links bind each participant to a room, role (`host` or `player`), and character slot.
- **Interactive Battle Map** — Konva canvas with pan/zoom, configurable square grid overlay, snap-to-grid token movement, and distance measurement in feet.
- **Server-Authoritative Realtime Sync** — Socket.IO over FastAPI validates all intents on the server, broadcasts versioned actions, and sends full `BoardState` snapshots on (re)connect.
- **D&D 2024 Rules Engine** — Isolated, pure-function rules module covering ability modifiers, proficiency bonuses, attack rolls vs. AC with advantage/disadvantage, damage types & resistances/vulnerabilities/immunities, and all 15 2024 conditions.
- **Combat & Fog of War** — Shared combat log, initiative tracker with turn enforcement, HP damage/healing controls, board pings/marks, and host-controlled hidden tokens filtered server-side.
- **Persistent Sessions** — PostgreSQL + Alembic persistence (with SQLite fallback for local tests) preserves rooms, characters, tokens, and action sequence numbers across restarts.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Python 3.14, FastAPI, Uvicorn, python-socketio, SQLAlchemy 2 (async) + asyncpg, Alembic, Pydantic, uv |
| **Frontend** | React 19, TypeScript, Vite 8, Konva (`react-konva`), `socket.io-client` |
| **Quality & Tests** | Ruff, Mypy (strict), wemake-python-styleguide (flake8), Pytest, Oxlint, Prettier, Vitest, Playwright |
| **Deployment** | Docker Compose (PostgreSQL 16, FastAPI backend, Nginx-served SPA, optional Redis) |

## Quick Start (Docker)

Run PostgreSQL, the backend (auto-migrated via Alembic), and the frontend (served by Nginx, reverse-proxying API and Socket.IO on a single origin):

```bash
cp .env.example .env          # optional; sensible defaults work out of the box
docker compose up --build
```

Open **http://localhost:8080** in your browser. PostgreSQL data and uploaded maps persist locally in `./.docker-data/` (git-ignored).

- **Custom port**: `APP_PORT=8090 APP_BASE_URL=http://localhost:8090 docker compose up --build` (keep both in sync — `APP_BASE_URL` is used for invite links and Socket.IO CORS).
- **Database only** (for running backend/frontend on the host): `docker compose up postgres`.
- **Optional Redis** (for multi-process scaling): `docker compose --profile cache up`.
- **Tear down**: `docker compose down` (delete `./.docker-data` to wipe local data).

## Local Development

### Backend (`backend/`)

Requires Python 3.14+ and [uv](https://docs.astral.sh/uv/).

```bash
cd backend
uv sync
uv run alembic upgrade head
uv run uvicorn app.main:app --reload --port 8000
```

Run the full backend verification suite (lint, format, strict typecheck, WPS styleguide, and tests):

```bash
cd backend
uv run ruff check .
uv run ruff format --check .
uv run mypy
uv run flake8 .
uv run pytest -q
```

### Frontend (`frontend/`)

Requires Node.js 24+.

```bash
cd frontend
npm ci
npm run dev
```

Run frontend checks and tests:

```bash
cd frontend
npm run lint          # oxlint
npm run format:check  # prettier
npm run test          # vitest
npm run build         # tsc -b && vite build
npm run e2e           # playwright multi-client sync test
```

## Project Layout

```text
backend/                 # FastAPI + Socket.IO server, D&D 2024 rules engine, Alembic migrations, pytest suite
frontend/                # React + Vite + Konva SPA, Vitest unit tests, Playwright e2e tests
docker-compose.yml       # Full-stack local deployment (Postgres, backend, nginx frontend, optional Redis)
CLAUDE.md                # Architecture guardrails and domain vocabulary
ROADMAP.md               # Phase-by-phase roadmap and backlog
STATE.md                 # Handoff log
```

## Autonomous Claude Code Setup

This repository was also built using a role-based Claude Code agent loop (`CLAUDE.md`, `ROADMAP.md`, `STATE.md`, `run-loop.sh`, and `.claude/agents/`):

- Interactive cycle: open `claude` and run `Use the orchestrator agent to run one cycle.`
- Headless loop: `./run-loop.sh` (stops automatically on `NEEDS HUMAN` entries in `STATE.md`, roadmap completion, or `MAX_CYCLES`).
