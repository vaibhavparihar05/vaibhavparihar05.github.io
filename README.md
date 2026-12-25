# Vaibhav Parihar — Portfolio

Personal portfolio site, hosted free on GitHub Pages at
**https://vaibhavparihar05.github.io** (once the repo is created and Pages
is enabled). Vanilla HTML/CSS/JS, zero build step, no external CDN/fonts —
system font stack, dark/light aware, responsive, accessible.

> I build tools for problems I actually live.

## How GitHub Pages works here

- Repo name must be exactly `vaibhavparihar05.github.io` (public).
- Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
- Every push to `main` redeploys automatically in about a minute. Cost: ₹0.
- `index.html` is the home page; `404.html` is served for unknown paths.

## Update instructions

1. Edit `index.html` / `styles.css` / `script.js` directly — no build.
2. Keep content truthful: project status labels honest (in progress vs
   CI green vs deployed), no fake demos/metrics/testimonials, AWS/GCP
   exposure only (no certification claimed).
3. Add a `CHANGELOG.md` entry for every update: date, what changed, why.
4. Preview locally: `python3 -m http.server 8000` then open
   http://localhost:8000
5. Commit with a conventional message, e.g. `feat: add project card`.

## Structure

- `index.html` — hero, projects, skills, experience, contact
- `styles.css` — theme variables, layout, dark/light
- `script.js` — theme toggle, footer year
- `404.html` — not-found page
- `docs/screenshot.png` — site screenshot (when captured)
