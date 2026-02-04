# CLAUDE.md - AI Assistant Guide for AgentGPT

This document provides guidance for AI assistants working on the AgentGPT codebase.

## Project Overview

AgentGPT is an open-source platform for assembling, configuring, and deploying autonomous AI agents in the browser. Users can create custom AI agents that autonomously execute tasks through reasoning, planning, and tool use powered by LLMs (primarily OpenAI's GPT models) with LangChain integration.

## Repository Structure

```
/AgentGPT
├── next/                    # Frontend (Next.js/React/TypeScript)
├── platform/                # Backend (FastAPI/Python)
├── db/                      # Database initialization (MySQL)
├── cli/                     # Interactive setup CLI tool
├── docs/                    # Documentation (multi-language)
├── .github/                 # GitHub workflows & templates
├── docker-compose.yml       # Container orchestration
└── setup.sh / setup.bat     # Setup automation scripts
```

## Technology Stack

### Frontend (`/next`)
- **Framework**: Next.js 13.5.6 with React 18
- **Language**: TypeScript 5.1
- **API**: tRPC for type-safe client-server communication
- **State**: Zustand for client state, React Query for server state
- **Database ORM**: Prisma (MySQL)
- **Styling**: TailwindCSS with Radix UI components
- **Auth**: NextAuth.js (Google, GitHub, Discord OAuth)
- **i18n**: next-i18next (10+ languages supported)

### Backend (`/platform`)
- **Framework**: FastAPI
- **Language**: Python 3.11+
- **Database ORM**: SQLAlchemy 2.0 (async)
- **Validation**: Pydantic (<2.0)
- **LLM**: LangChain 0.0.295 + OpenAI
- **Tools**: Web search (Serper), Wikipedia, code execution, image generation (Replicate)
- **Dependency Management**: Poetry

### Database
- MySQL 8.0 with utf8mb4 character set
- Port: 3307 (internal), 3308 (external)

## Development Commands

### Frontend (`/next`)
```bash
npm install          # Install dependencies
npm run dev          # Start development server (port 3000)
npm run build        # Production build
npm run lint         # ESLint with auto-fix
npm test             # Run Jest tests
npx prisma generate  # Generate Prisma client
npx prisma db push   # Push schema changes
```

### Backend (`/platform`)
```bash
poetry install                          # Install dependencies
poetry run python -m reworkd_platform   # Start server (port 8000)
poetry run pytest -vv .                 # Run tests (requires MySQL)
poetry run black .                      # Format code
poetry run isort .                      # Sort imports
poetry run mypy reworkd_platform        # Type checking
poetry run flake8 --count .             # Linting
```

### Docker
```bash
docker-compose up --build   # Start all services
docker-compose down         # Stop services
```

## Code Style & Conventions

### Frontend (TypeScript/React)

1. **Import Order** (enforced by ESLint):
   - builtin → external → internal → sibling/parent → index
   - Alphabetized within groups
   - Newlines between groups

2. **Type Imports**: Use `import type` for type-only imports:
   ```typescript
   import type { User } from "./types";
   ```

3. **i18n**: Always import from `next-i18next`, not `react-i18next`:
   ```typescript
   import { useTranslation } from "next-i18next";
   ```

4. **Components**: Functional components with hooks
5. **State**: Zustand stores with slice pattern for client state
6. **Validation**: Zod schemas for runtime validation

### Backend (Python)

1. **Formatting**: Black (auto-formatted)
2. **Import Sorting**: isort with black profile
3. **Type Hints**: Required (strict mypy configuration)
4. **Linting**: flake8 with wemake-python-styleguide

Pre-commit hooks enforce all of the above automatically.

## Key Directories

### Frontend
- `next/src/pages/` - Next.js routes
- `next/src/components/` - React components
- `next/src/server/api/` - tRPC routers
- `next/src/stores/` - Zustand state stores
- `next/src/services/` - Business logic
- `next/src/hooks/` - Custom React hooks
- `next/src/types/` - TypeScript definitions
- `next/prisma/` - Database schema

### Backend
- `platform/reworkd_platform/web/api/agent/` - Agent API endpoints
- `platform/reworkd_platform/web/api/agent/tools/` - Agent tools (search, code, etc.)
- `platform/reworkd_platform/services/` - External services (AWS, OAuth, etc.)
- `platform/reworkd_platform/db/` - Database models and DAOs
- `platform/reworkd_platform/schemas/` - Pydantic schemas
- `platform/reworkd_platform/tests/` - Pytest tests

## Database Schema (Prisma)

Key models:
- `User`, `Account`, `Session` - Authentication
- `Agent`, `AgentTask` - Agent definitions
- `Run`, `NewRun`, `Task` - Agent execution history
- `Organization`, `OrganizationUser` - Multi-tenancy
- `OAuthCredentials` - External service OAuth tokens

## Environment Variables

Copy `.env.example` to `next/.env` and configure:

**Required**:
- `REWORKD_PLATFORM_OPENAI_API_KEY` - OpenAI API key
- `NEXTAUTH_SECRET` - Random secret for auth
- `DATABASE_URL` - MySQL connection string

**Optional integrations**:
- `REWORKD_PLATFORM_SERP_API_KEY` - Web search
- `REWORKD_PLATFORM_REPLICATE_API_KEY` - Image generation
- OAuth providers: `GOOGLE_CLIENT_*`, `GITHUB_CLIENT_*`, `DISCORD_CLIENT_*`

## Testing

### Frontend
- Framework: Jest + React Testing Library
- Location: `next/__tests__/`
- Run: `npm test`

### Backend
- Framework: Pytest with async support
- Location: `platform/reworkd_platform/tests/`
- Run: `poetry run pytest -vv .`
- Note: Requires MySQL running (uses `reworkd_platform_test` database)

## Common Tasks

### Adding a new API endpoint (Backend)
1. Create schema in `platform/reworkd_platform/schemas/`
2. Add route in `platform/reworkd_platform/web/api/`
3. Register in router

### Adding a new agent tool
1. Create tool in `platform/reworkd_platform/web/api/agent/tools/`
2. Register in tool registry
3. Add any required API keys to environment

### Adding a new frontend page
1. Create page in `next/src/pages/`
2. Add translations in `next/public/locales/*/`
3. Update navigation if needed

### Adding a new tRPC procedure
1. Create/update router in `next/src/server/api/routers/`
2. Use `publicProcedure` or `protectedProcedure`
3. Types are automatically inferred

## Architecture Notes

- Frontend communicates with backend via REST (`NEXT_PUBLIC_BACKEND_URL`)
- tRPC is used for frontend-specific API routes
- Agent execution happens in the Python backend
- Mock mode available for testing without API calls (`REWORKD_PLATFORM_FF_MOCK_MODE_ENABLED`)
- Max execution loops configurable via `NEXT_PUBLIC_MAX_LOOPS`

## Commit Message Convention

Use imperative mood with capitalized verb:
- `Add new feature for X`
- `Fix bug in Y`
- `Update documentation for Z`
- `Refactor component A`

## Branch Naming

- `feature/description` - New features
- `fix/description` - Bug fixes
- `docs/description` - Documentation updates

## Important Files

- `/docker-compose.yml` - Service orchestration
- `/next/next.config.mjs` - Next.js configuration
- `/next/prisma/schema.prisma` - Database schema
- `/next/.eslintrc.json` - Frontend linting rules
- `/platform/pyproject.toml` - Backend dependencies and config
- `/platform/.pre-commit-config.yaml` - Pre-commit hooks
- `/.env.example` - Environment template
