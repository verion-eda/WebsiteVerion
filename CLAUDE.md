# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Marketing/landing page for Verion EDA (verion-eda.com) — a GPU-accelerated RTL simulation tool. Single-page Astro site with Tailwind CSS. Deployed to GitHub Pages via GitHub Actions on push to `main`.

## Commands

- `npm run dev` — Start dev server at http://localhost:4321
- `npm run build` — Production build to `dist/`
- `npm run preview` — Preview production build locally
- `npm run favicon` — Regenerate `public/favicon.ico` from `public/chipicon.svg` (requires ImageMagick)
- `nix develop` — Enter Nix dev shell (Node.js 22 + npm)

No test suite or linter is configured.

## Architecture

**Stack:** Astro 4 + Tailwind CSS 3, static output (no SSR).

**Page structure:** Single page (`src/pages/index.astro`) renders `Nav → Hero → Team → Footer`. This is an interim holding page until a new direction is decided.

**Parked components:** `Problem`, `Product`, `CodeExample`, `Waitlist`, `AgenticReady` and `HowItWorks` are kept in `src/components/` on purpose but not imported. Don't delete them. They are still in Tailwind's content glob, so their classes must use current token names. `Waitlist.astro` uses Web3Forms if revived.

**Contact:** The site's only contact path is `mailto:info@verion-eda.com`, used by the nav button, the hero button and the footer.

**Nav:** No hamburger menu. Mobile shows the logo plus the "Get in touch" button; the "Team" link appears from `md` up.

**Layout:** `src/layouts/Base.astro` provides the HTML shell, font loading (Inter, JetBrains Mono via Google Fonts), global CSS (restrained dark theme with subtle grid background and muted cyan accent), and GSAP ScrollTrigger for `.reveal` scroll animations. `.reveal` starts at opacity 0, so there is a fallback handshake: `<html class="no-js">` is removed by an inline `<head>` script, which re-adds it after 3s unless the GSAP module has set `data-reveal-ready` on `<html>`. The module sets that attribute last, after Lenis and every reveal tween exist, and skips the reveal tweens if the fallback already fired. Keep that order.

**Styling:** Dark theme with custom `verion-*` color palette (restrained cyan accent, subtle glow on the hero headline) and custom animations defined in `tailwind.config.mjs`. Colour tokens are named by role: `accent` (cyan, primary), `accent-2` (blue) and `accent-3` (mint) for secondary accents, `heading` for headings, and `subtle` / `muted` as the secondary text tiers. Both text tiers meet WCAG AA: `subtle` (#a0a0b0) is 7.90:1 on `bg` and 7.67:1 on `surface`; `muted` (#7d7d8d) is 5.03:1 and 4.88:1. Opacity modifiers (e.g. `text-verion-muted/60`) push them below AA. Box-shadow tokens are `ring-accent`, `ring-accent-strong`, `ring-accent-2` and `ring-inner`. Global utility classes (`card-glow`, `text-glow`, `btn-neon`, `neon-line`, `reveal`) are in `Base.astro`'s `<style>` block, not in separate CSS files. `Base.astro` also defines `--verion-accent-rgb` for hand-written CSS as `rgb(var(--verion-accent-rgb) / α)`, global `focus-visible` outlines on links and buttons, and a reduced-motion override for `animate-fade-in`.

**Chip graphic:** `VerionChip.astro` is a canvas animation that initialises every instance on the page (the hero renders a desktop and a mobile instance). Hidden (0×0) instances skip work until they become visible.

**Deployment:** GitHub Actions workflow (`.github/workflows/deploy.yml`) runs `npm ci && npm run build` and deploys `dist/` to GitHub Pages. Custom domain `verion-eda.com` via `public/CNAME`.

**Static assets:** `public/` contains `chipicon.svg` (SVG favicon source), `favicon.ico` (generated, Safari fallback), `apple-touch-icon.png`, `hero-chip.jpg`, and `CNAME`. The favicon link order in `Base.astro` is `.ico` → SVG → apple-touch-icon ("golden favicon" pattern) — Safari needs the `.ico` at the root to render the icon reliably.
