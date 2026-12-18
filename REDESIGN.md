# ORCA Marine - frontend redesign notes

Scope: frontend styling only. `backend/` (all ten agents, orchestration, API contracts, services, data) is byte-for-byte untouched (`git diff -- backend` is empty).

## What changed
- New "deep-sea operations centre" theme: midnight navy surfaces, electric-cyan accent, blue-grey type, brighter risk colours tuned for dark backgrounds.
- Done through design tokens, so every page, panel, chart and the map inherit it: `tailwind.config.js` (token values; names kept) and `src/index.css` (component layer: panels, buttons, tabs, fields, map frame, Leaflet controls).
- Display typeface: Sora (+ Noto Sans Devanagari for Hindi/Marathi), replacing Fraunces serif. Fonts are self-hosted via @fontsource, so the demo stays offline-safe.
- Map: same OpenStreetMap tiles, restyled with a CSS night filter (no new tile provider, no key). Zones, route, storm, buoys unchanged in behaviour.
- Risk dial, timeline, PFZ list, agent crew, System page, landing hero recoloured for the dark theme.
- Only new dependencies: `@fontsource-variable/sora`, `@fontsource-variable/noto-sans-devanagari`.

## Modified files (frontend only)
frontend/index.html, frontend/package.json, frontend/package-lock.json, frontend/tailwind.config.js, frontend/src/index.css, frontend/src/main.tsx,
frontend/src/App.tsx, frontend/src/components/{AgentTrace,AuthorityPanel,ChatPanel,FishingPanel,GuidedTour,Landing,MarineMap,PFZList,RiskDial,RiskTimeline,SystemPanel,glyphs}.tsx,
frontend/dist/** (rebuilt production bundle - the backend serves this folder).
Every changed line in .tsx files is a class string, colour or font name; no handlers, state, fetch calls or voice code were edited.

## Run on Windows (unchanged workflow)
Double-click `RUN-ORCA.bat`, then open http://127.0.0.1:8000. `frontend/dist` is already rebuilt, so Node is NOT needed just to run.
To rebuild after editing UI: `cd frontend` -> `npm ci` -> `npm run build`.
Dev mode: `dev.ps1` (Vite on :5173 proxying /api to :8000).

## Deploy the frontend on Vercel
The UI calls relative `/api/...`, and the backend is a long-running FastAPI process, so host the backend separately (Render, Railway, a VM...) and let Vercel proxy `/api`.
1. Import the repo in Vercel; Root Directory `frontend`, Framework Vite, Build `npm run build`, Output `dist`.
2. Add `frontend/vercel.json` (use your real backend URL):
   {"rewrites":[{"source":"/api/:path*","destination":"https://YOUR-BACKEND-HOST/api/:path*"}]}
3. Deploy. Check CORS/health at `https://YOUR-BACKEND-HOST/api/health`.
Not deployed or tested on Vercel from here.

## Environment variables
Frontend: none. Backend (all optional, unchanged): ORCA_DATA_MODE (DEMO/LIVE), ORCA_LIVE_TIMEOUT, ORCA_USE_LLM, ORCA_LLM_MODEL, ANTHROPIC_API_KEY (only if the optional LLM path is enabled; never put it in the frontend).

## Test results (headless Chromium + live backend, 18 Dec 2026)
PASS: production build; backend smoke_test.py (all demo checks); startup/landing; all 4 nav tabs; 5 scenarios via deep links (safe, danger, cyclone, pfz, route); typed chat answered; Hindi switch; guided tour starts; PFZ ranked grounds + markers; route and geofence zones rendered; agent crew panel; 0 JS errors; every /api call returned 200.
NOT verified: real microphone input and speech output (no audio hardware in the test environment; voice code is unchanged and the mic/voice controls render); real OSM map tiles and the night tile filter (sandbox had no internet - tiles must be checked on a networked laptop); other Authority CSV export; Vercel deployment; very large external displays.
