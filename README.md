# Intelligent Code Review Assistant (ICRA)

AI-powered code review that understands your codebase, not just your diff.

ICRA integrates with GitHub to automatically analyse pull requests and post deep, context-aware review comments. Unlike generic linters, it retrieves relevant code from your own repository via Retrieval-Augmented Generation (RAG), so findings are grounded in your team's conventions — catching architectural inconsistencies, security anti-patterns, and logic errors that rule-based tools miss.

> **Status:** Work in progress. The full product spec lives in [`PRD_CodeReviewAssistant.md`](./PRD_CodeReviewAssistant.md). Azure DevOps support is designed for, and planned after the GitHub flow.

## Why

1. **Reviewer bandwidth is the bottleneck.** Senior engineers spend a disproportionate share of their time on reviews that could be caught automatically — style violations, common security mistakes, missing error handling, patterns inconsistent with team conventions.
2. **Generic tools miss context.** ESLint and SonarQube are excellent for rules they know about, but they cannot reason about whether a new authentication flow is consistent with existing patterns, or whether a new service boundary violates the team's domain architecture.

ICRA handles the mechanical and context-aware review burden so human reviewers can focus on intent, design tradeoffs, and business logic. It is advisory only — it never merges or blocks a PR.

## How it works

```
GitHub Webhook (PR opened/updated)
        │
        ▼
  API / Webhook Handler (Hono.js on Bun)
        │
        ▼
  Job Queue (BullMQ + Redis)
        │
        ├──► Diff Parser & Chunker
        │         └──► RAG Retriever (pgvector) ──► codebase embedding index
        │
        ├──► LLM Orchestrator (LangChain.js, Groq / Cohere)
        │
        └──► GitHub Review Writer (Octokit)
                  └──► Inline comments on the PR

  Persistence: PostgreSQL + pgvector (Drizzle ORM)
  Frontend:    Next.js 14 dashboard
```

- **Webhook ingestion** — verifies the `X-Hub-Signature-256` HMAC on every GitHub webhook, responds fast, and enqueues processing asynchronously.
- **Diff parsing & chunking** — fetches the PR diff via the GitHub REST API, parses it into structured file diffs, and splits large files into overlapping chunks that stay within LLM context limits. Binary and generated files are skipped.
- **Codebase RAG** — source files are chunked, embedded, and stored in pgvector. At review time, the most similar codebase chunks are retrieved so the model reviews against your actual patterns.
- **LLM review generation** — structured, categorised findings (security, correctness, architecture, performance, style) with severity levels (critical, warning, suggestion), validated with Zod schemas.
- **Inline PR comments** — findings are posted as a single GitHub pull request review at the exact changed lines.
- **Feedback loop** — developers can accept, dismiss, or edit each comment, feeding continuous improvement.
- **Dashboard** — a Next.js frontend for per-repository review trends and team-level insights.

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime / package manager | Bun (workspaces monorepo) |
| API | Hono.js, Octokit, BullMQ, Zod, Pino |
| AI / RAG | LangChain.js, Groq, Cohere embeddings, pgvector |
| Database | PostgreSQL 16 + pgvector, Drizzle ORM |
| Queue / cache | Redis 7 |
| Frontend | Next.js 14, React 18, Tailwind CSS, lucide-react |
| Language | TypeScript throughout |

## Repository layout

```
apps/
  api/        # @icra/api — Hono API, webhook handler, review pipeline
  web/        # @icra/web — Next.js dashboard
packages/
  shared/     # @icra/shared — shared types and schemas
docker-compose.yml
PRD_CodeReviewAssistant.md
```

## Getting started

### Prerequisites

- [Bun](https://bun.sh) 1.2+
- Docker (for PostgreSQL + pgvector and Redis)
- A GitHub App (for webhook + PR access)
- Groq and/or Cohere API keys

### Setup

```bash
git clone https://github.com/vermashaurya/CodeReview-Agent.git
cd CodeReview-Agent
bun install
cp .env.example .env   # fill in the values below
docker compose up -d postgres redis
bun run db:migrate
bun run dev
```

The API runs on `http://localhost:3001` and the dashboard on `http://localhost:3000`.

### Environment variables

See [`.env.example`](./.env.example):

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection string |
| `GITHUB_APP_ID` / `GITHUB_APP_PRIVATE_KEY` | GitHub App credentials |
| `GITHUB_WEBHOOK_SECRET` | Webhook HMAC verification |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | GitHub OAuth |
| `GROQ_API_KEY` / `COHERE_API_KEY` | LLM and embedding providers |
| `TOKEN_ENCRYPTION_KEY` | Encryption key for stored tokens |
| `NEXTAUTH_SECRET` / `NEXTAUTH_URL` | Dashboard auth |

### Useful scripts

```bash
bun run dev        # API + web together
bun run dev:api    # API only
bun run dev:web    # Dashboard only
bun run build      # Build shared, API, and web
bun run check      # Typecheck all workspaces
bun run db:generate
bun run db:migrate
```

## Roadmap

- [ ] Azure DevOps service-hook ingestion
- [ ] Static analysis (ESLint / Semgrep) findings fed into the LLM context
- [ ] Incremental codebase re-indexing on push to `main`
- [ ] Per-repository review policies and model selection
- [ ] Real-time dashboard updates

## License

MIT © Shaurya Verma. See [`LICENSE`](./LICENSE).
