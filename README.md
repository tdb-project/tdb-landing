# tdb-landing

Landing page for **The Data-Bridge**, served at https://tdb.asvanlabs.com
via GitHub Pages. Static HTML (no build step).

- `index.html` — the page
- `CNAME` — custom domain binding for GitHub Pages
- `.nojekyll` — serve files as-is (skip Jekyll)
- `404.html`, `robots.txt`, `sitemap.xml` — error page and crawler files (update `sitemap.xml`'s `lastmod` when the page changes)
- **Mark:** the arch-bridge tile (same family as the Asvan Labs `<A>`), inline in `index.html` and `404.html` and as the favicon data URI; the file version is `asvanlabs-site/tdb-mark.svg` and `tdb-docs/docs/assets/logo.svg`. Change all of them together.
- `.well-known/security.txt` — security contact (RFC 9116), points to `security@tdb.asvanlabs.com` and the docs' Security & updates page; **renew `Expires` before 2027-11-13**
- **Design (from 2026-12-11):** light, with the Asvan Labs brand layer shared with asvanlabs.com and the docs: blue
  `#2563EB` / hover `#1D4ED8`, Geist (text and headings, 600) and JetBrains Mono served from `fonts/` (OFL), section labels
  in teal monospace capitals (`--progress-ink`, `#0F766E`). No Google Fonts; `og.png` is in the same style (re-rendered 2026-12-11).
- `fonts/` — Latin subsets of Geist and JetBrains Mono, copied from `asvanlabs-site/fonts/`.
- `og.png` — the social card (1200×630; the docs carry the same file as `docs/assets/og.png`), rendered from `brand/og.html` with Playwright at 1200×630, scale 1 (recipe: `tdb-internal/docs/decisions/handover-2026-11-11.md`); edit the HTML, never the PNG; `media/` — the 60-second tour video (`tour.webm`, `tour.mp4`, `tour-poster.jpg`), recorded on the community 0.18.4 image with `tdb-internal/scripts/record_demo/record_demo.sh <version>`; re-record it, never edit the files, and update the caption in `index.html`

Edit `index.html` and push to `main`; GitHub Pages redeploys automatically.
