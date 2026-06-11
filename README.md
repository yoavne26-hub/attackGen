# AttackGen — Red Team Attack Dataset Generator

A full-stack Red Team tool built for an AI Red vs. Blue Bootcamp, designed as more than a simple script that prints fake commands.
Given one or more process-level attack scenarios, AttackGen produces a realistic, labeled dataset of ~220 process commands — **exactly 20 malicious** steps hidden inside ~200 benign noise commands — together with a written attack narrative that explains the operation step by step.

It is part dataset generator, part LLM orchestration exercise, and part product: a PostgreSQL command pool, a Python composition engine, a FastAPI backend, and a React frontend, all wired together behind a one-click launcher.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688)
![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite%20%2B%20TS-61DAFB)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791)
![Tailwind](https://img.shields.io/badge/UI-Tailwind%20CSS-38BDF8)

---

## Overview

AttackGen simulates the Red Team side of a detection exercise. The Blue Team receives a CSV of process executions (`process_name, command_line`) and must find the attack hidden inside everyday system noise. AttackGen's job is to make that challenge realistic:

- a curated PostgreSQL pool of real-world malicious and benign command lines
- 10 selectable attack scenarios (ransomware, lateral movement, credential dumping, reverse shell, crypto miner, data exfiltration, privilege escalation, persistence, SQL exploitation, defense evasion)
- scenario-aware composition that orders malicious steps into a coherent kill chain (discovery → staging → persistence → execution → cleanup → impact)
- an LLM-written attack story that narrates what the "attacker" did and why
- labeled, scored, and ground-truth CSV exports for running the actual exercise

The output contract is strict by design: **exactly 20 malicious commands blended into ~200 benign ones**, so every generated round is a fair, comparable challenge.

---

## Why This Project Is Interesting

This project stands out because it treats attack simulation as a data-generation and orchestration problem, not just a list of scary commands.

Key strengths:

- **LLM skills with a deterministic safety net.** Two Claude skills (run via Azure OpenAI) drive generation: `command-picker` selects and orders the best 20 malicious + 200 benign commands from the pool, and `attack-story-writer` turns the selection into a narrative. Both live in `.claude/skills/`. If no LLM key is configured, generation falls back to a deterministic composer and story template — **the demo never fails**.
- **Scenario realism through weighted kill chains.** Each scenario defines its own phase weights (a ransomware run is impact-heavy, credential dumping is discovery- and staging-heavy), so the malicious slice of every dataset actually looks like the chosen attack.
- **A real product surface.** Scenario cards, generation stats, a dataset table, and CSV downloads — the tool is usable by a non-author, which is the point of a Red vs. Blue exercise.
- **Honest separation of knowledge.** `label` and `attack_type` exist for the Red Team's ground truth and UI display only; they are stripped from the scored CSV handed to the Blue Team.

---

## Feature Breakdown

### Dataset Generation

- Exactly 20 malicious + ~200 benign commands per round, blended and shuffled
- Output columns: `process_name, command_line, label`
- Multi-scenario generation (combine attack methods in a single dataset)
- Optional seed for reproducible rounds
- Linux command pool included (`sql/seed_sample_commands.sql`); the schema supports Windows as well

### LLM-Driven Composition

- `command-picker` skill: selects malicious + benign commands from the PostgreSQL pool and orders them into a believable attack sequence
- `attack-story-writer` skill: writes the attack narrative from the picked commands
- Deterministic composer/template fallback when no Azure OpenAI key is configured

### Web Application

- Scenario cards for choosing one or more attack methods
- Target OS selection (Linux / Windows profiles)
- Generated story, totals, and a full dataset table in the browser
- One-click downloads of the labeled, scored (label-stripped), and ground-truth CSVs

---

## System Architecture

PostgreSQL command pool → Python composer / command-picker skill → FastAPI API → React frontend

| Module | Responsibility |
|--------|---------------|
| `sql/schema.sql`, `sql/seed_sample_commands.sql` | The `command_lines` pool — schema and sample Linux data |
| `attackgen/` | Core Python package: composer, models, config, exporters, PostgreSQL command source, CLI |
| `backend/` | Scenario catalog and skill-driven picker/generator logic |
| `scenario_profiles.py` | Per-scenario kill-chain phase weights and benign-noise category mix |
| `api.py` | FastAPI HTTP layer (port 8000) — health, scenarios, generation |
| `story.py` | Attack-story generation (skill-backed with template fallback) |
| `.claude/skills/` | `command-picker` and `attack-story-writer` skill definitions |
| `frontend/` | React + Vite + TypeScript + Tailwind UI (port 5173, proxies `/api` → `:8000`) |
| `run.command` | One-click launcher for all three tiers |
| `scripts/` | Standalone utilities for building and transforming the command pool |
| `examples/` | Example API/CLI requests and sample output CSVs |
| `tests/` | Unit tests for the composer, picker, exporters, config, models, CLI, and DB source |

See `docs/INTEGRATION.md` for the full architecture and Red/Blue integration details.

---

## Quick Start

### One-Click Run

Double-click **`run.command`** (or run `./run.command` in a terminal). It starts all three tiers, seeds the database if needed, and prints where each is running:

```
🗄  Database  postgresql://attackgen:changeme@localhost:5432/attackgen
⚙  Backend   http://localhost:8000   (API docs: http://localhost:8000/docs)
🎨  Frontend  http://localhost:5173   ← open this
```

It uses a local PostgreSQL on `:5432` if one is already running, otherwise it brings one up with `docker compose up`. Python dependencies are isolated in a `.venv`. Press **Ctrl+C** (or close the window) to stop everything.

### Manual Run

```bash
# 1. Database (Docker)
docker compose up -d

# 2. Backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export DATABASE_URL="postgresql://attackgen:changeme@localhost:5432/attackgen"
uvicorn api:app --reload --port 8000

# 3. Frontend (proxies /api → :8000)
cd frontend && npm install && npm run dev
```

To enable LLM-driven generation, copy `.env.example` and configure the Azure OpenAI credentials; without them, the deterministic fallback is used automatically.

---

## Usage Flow

1. Select one or more **attack methods** (scenario cards).
2. Choose the target OS (**Linux** — the sample database is Linux-only for now).
3. Click **Generate Attack** and review the story, stats, and dataset table.
4. Download the labeled / scored / ground-truth CSVs and hand the scored file to the Blue Team.

---

## API

| Endpoint | Description |
|----------|-------------|
| `GET /api/health` | `{ status, db }` — service and database health |
| `GET /api/scenarios` | Scenario cards for the UI |
| `POST /api/generate` | `{ scenarios: string[], os_profile: "linux"\|"windows", seed? }` → `{ story, scenario, totals, rows[{process_name, command_line, label, attack_type}], malicious[...] }` — exactly 20 malicious + 200 benign, blended |

> `attack_type` is for UI display only; it (and `label`) are stripped from the Blue Team's scored CSV.

---

## Project Structure

```
attackGen/
├── api.py                  # FastAPI entry point (uvicorn api:app)
├── story.py                # Attack-story generation (skill-backed + fallback)
├── scenario_profiles.py    # Kill-chain phase weights per scenario
├── run.command             # One-click launcher (DB + backend + frontend)
├── docker-compose.yml      # PostgreSQL service
├── attackgen/              # Core package: composer, models, config, exporters, CLI
├── backend/                # Scenario catalog + skill-driven picker/generator
├── frontend/               # React + Vite + TypeScript + Tailwind UI
├── sql/                    # Schema + sample Linux command pool
├── data/                   # CSV command pools used as the picker fallback
├── scripts/                # Command-pool build/transform utilities
├── examples/               # Sample requests (JSON) and output CSVs
├── docs/                   # Integration guide, bootcamp brief, design docs
├── .claude/skills/         # command-picker + attack-story-writer skills
└── tests/                  # Unit test suite
```

---

## Testing

```bash
source .venv/bin/activate
python -m pytest tests/
```

The suite covers the composer, command picker, exporters, configuration, models, CLI, and the PostgreSQL command source.
