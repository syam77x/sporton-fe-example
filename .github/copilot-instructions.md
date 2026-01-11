<!-- Copilot instructions tailored to this repository. Keep concise. -->
# Copilot / AI Agent Instructions

This repository is a small Next.js 16 (App Router) TypeScript frontend using TailwindCSS and pnpm. Below are focused, actionable points that help an AI agent be productive immediately.

- Purpose: UI demo storefront. Most data is static in-component arrays and images under the `public/images` folder. No API server is present.

- Project entry points:
  - Root app: [app/(landing)/layout.tsx](app/(landing)/layout.tsx#L1) — global layout, `Header`/`Footer` composition.
  - Pages live under `app/(landing)/...` (e.g. product detail at [app/(landing)/product/[id]/page.tsx](app/(landing)/product/[id]/page.tsx#L1)).

- Scripts / workflow:
  - Development: use `pnpm run dev` (runs `next dev`). See `package.json` scripts.
  - Build: `pnpm run build` (runs `next build`).
  - Lint: `pnpm run lint` (runs `eslint`).

- Conventions & patterns to follow when editing:
  - App Router + Server Components: files in `app/` default to server components. Only add `"use client"` at the top when the component requires client-side state, effects, event listeners, or browser-only APIs.
    - Example client components already in repo: [app/(landing)/components/layouts/header.tsx](app/(landing)/components/layouts/header.tsx#L1), [app/(landing)/components/product-detail/product-actions.tsx](app/(landing)/components/product-detail/product-actions.tsx#L1), [app/(landing)/components/ui/file-upload.tsx](app/(landing)/components/ui/file-upload.tsx#L1).
  - Feature grouping: UI is organized by route/feature under `app/(landing)/components/*` (e.g. `home`, `checkout`, `product-detail`) — keep new components in the same feature folder.
  - Utilities: shared helpers live in `app/utils/` (e.g. `price-formatter.tsx`) — prefer these over duplicating logic.
  - Static assets: images are served from `public/images/*`. Components reference them via `/images/...`.

- Styling & assets:
  - Global styles: [app/globals.css](app/globals.css#L1). Tailwind is configured in `postcss.config.mjs` and `tailwindcss` in `devDependencies`.
  - Fonts are loaded with `next/font` in the layout.

- Important code patterns to respect:
  - Route segment grouping: the repo uses a grouped route `(landing)` to scope the storefront pages. Avoid renaming unless updating imports and route links.
  - Simple local data: product listings are arrays inside components (e.g. `ProductsSection` in `app/(landing)/components/home/products.tsx`). When adding features that need persistent data, prefer injecting a mock data provider or clearly document where to swap in a remote API.
  - Localization/currency: `price-formatter.tsx` formats currency to `id-ID` / `IDR`. Keep that utility if handling prices.

- Where to look for behavior examples:
  - Product list + link to detail: [app/(landing)/components/home/products.tsx](app/(landing)/components/home/products.tsx#L1)
  - Product detail: [app/(landing)/product/[id]/page.tsx](app/(landing)/product/[id]/page.tsx#L1)
  - Cart / Checkout UI: `app/(landing)/components/checkout/*`

- Code-change guidance for PRs / edits:
  - Preserve file-level TypeScript signatures. This repo uses explicit prop types and default exports.
  - When introducing client-side behavior, add `"use client"` and keep the component file co-located with related UI.
  - Keep styling via Tailwind classes — avoid adding global CSS unless necessary.

- Quick debugging tips:
  - If components fail to render in dev, check for missing `"use client"` when using hooks or browser APIs (console error indicates client-only usage).
  - Asset 404s: ensure the referenced path matches `public/images/...` and file names (case matters on some deploy targets).

If anything here is unclear or you'd like more examples (component-level patterns, typical prop shapes, or testing guidance), tell me which area to expand. I'll adjust the instructions accordingly.
