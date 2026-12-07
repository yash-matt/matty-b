# Matty-B — Frontend

Next.js + Tailwind CSS dashboard for visualizing Soroban contract resource heatmaps.

This directory was split from the [matty-b](../matty-b) monorepo.
The backend (Rust core server, smart contracts) lives in `../matty-b`.

## Stack

- Next.js (Pages router)
- Tailwind CSS
- React 19

## Development

```bash
# install dependencies
npm install        # or yarn / pnpm

# run dev server (expects backend at http://localhost:8080)
npm run dev

# production build
npm run build
npm start
```

## Docker

```bash
# standalone (set NEXT_PUBLIC_API_URL to point at the backend)
NEXT_PUBLIC_API_URL=http://localhost:8080 docker compose up --build

# full stack (run from ../matty-b)
cd ../matty-b && docker compose up --build
```

## Environment

Copy `.env.example` to `.env.local` and fill in the values before running.
