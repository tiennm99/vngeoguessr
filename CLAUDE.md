# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Documentation

For detailed information about this project, refer to the documentation files in `/docs/`:

- **[Project Overview](/docs/project-overview.md)** - Project summary, key characteristics, and game mechanics
- **[Features](/docs/features.md)** - Detailed game features, scoring system, and security measures
- **[Tech Stack](/docs/tech-stack.md)** - Complete technology stack and dependencies
- **[Development Guidelines](/docs/development.md)** - Development commands, coding standards, and best practices
- **[Game Flow](/docs/game-flow.md)** - Complete gameplay flow from start to finish
- **[Project Structure](/docs/project-structure.md)** - Directory organization and file purposes
- **[Leaderboard Backup](/docs/leaderboard-backup.md)** - Weekly backup, decrypting it, and restoring the boards

## Quick Reference

**Development Commands:**
- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build the application for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint
- `npm test` - Run tests against the in-memory Redis fake (no service needed)
- `npm run test:integration` - Same tests against local Redis (`npm run redis:up` first)

**Key Guidelines:**
- **JavaScript Only**: No TypeScript files (.ts, .tsx)
- **Function Parameters**: Use individual parameters, not object destructuring, in library functions, scripts and route helpers. React components take a single props object and destructure it, as every component here does
- **File Modifications**: Only modify source code, `/docs`, and `/plans`
- **Generated Data**: `src/data/` is build output; the panorama index lives in
  Neon Postgres, seeded from gitignored `data-build/panos/` artifacts. Change
  the scripts in `scripts/`, never the generated files
- **Client Safety**: `src/lib/pano-index.js` and `src/lib/pano-db.js` are
  server-only. Client components use `src/lib/regions.js`
- **Security**: Never expose secrets or keys
- **Testing**: Run `npm test` for changes under `src/lib/` or `src/data/`; inform user when complete - they handle manual testing of the UI

## Critical Instructions

When working on this codebase, always:
1. Read the relevant documentation files in `/docs/` for context
2. Follow the JavaScript-only approach with individual function parameters
3. Maintain server-side security for game sessions, coordinates, and the
   district a panorama resolved to
4. Use existing patterns and libraries already present in the codebase
5. Highlight any configuration file changes for manual processing
6. Ship by committing and pushing to `main`: Vercel deploys it to production.
   Never run `vercel deploy` or `vercel --prod`; use the `vercel` CLI only for
   read-only work (`logs`, `inspect`, `projects ls`)
7. Keep the providers and stack (Vercel, Upstash, Neon, Mapillary, Next.js,
   plain JS). Architecture changes on that stack are fine; report anything that
   could cost money (a paid service, a plan upgrade, a provider swap) instead of
   doing it
8. The panorama CDN URL may let a client derive the Mapillary image id, and
   with it the answer, before guessing. The owner accepts this risk: do not
   change image-URL handling for it or list it as a new review finding

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
