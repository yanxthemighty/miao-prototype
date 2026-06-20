# MiAO · Esoteric Studio — UI Prototype

A high-fidelity, interactive UI prototype for **MiAO**, a centralised esoteric platform that
brings Western and Eastern divination tools (Tarot, Lenormand, Astrodice, Runes, I Ching,
Bazi, Incense, The Book of Answers) under one calm, minimalist app.

This is a **single-file, click-through prototype** — no build step, no backend. Open it in a
browser and explore the full navigation, the draggable 78-card tarot fan, and every screen.

---

## View it

**Option A — just open the file**
Double-click `index.html`, or drag it onto a browser window.

**Option B — local server (recommended for accurate fonts/rendering)**
```bash
# from this folder
python3 -m http.server 8000
# then visit http://localhost:8000
```

**Option C — live link via GitHub Pages**
Once pushed to GitHub: repo **Settings → Pages → Deploy from branch → `main` / root**.
Your shareable URL will be `https://<your-username>.github.io/<repo-name>/`.

> Best viewed in a narrow window or your browser's mobile device toolbar — the canvas is
> locked to a **375 × 812** phone frame.

---

## What's inside

**Screens**
- **ASK (home)** — the *MiAO* wordmark, the lapis-collared Abyssinian mascot resting its paws on
  a recessed prompt input, the lavender ASK button, and quick-draw shortcuts.
- **Menu** — slide-in tool drawer; Western tools in lavender, Eastern tools in bronze.
- **Messages** — community feed in a chat-style layout.
- **Astrology** — animated natal-chart wheel (12 houses, planet points).
- **Profile** — Big Three, Four-Pillars Bazi, and saved readings.
- **Tarot — Pick** — a draggable **78-card fan**; drag to browse, tap to choose.
- **Tarot — Reading** — full card detail with oracle quote and a 4-attribute panel
  (Tarot set · Horoscope · Element · Planet).

**Design system**
- **Two themes:** a light lavender *neumorphic* theme for the main app, and a dark bronze
  *divination* theme reserved for the tarot pick/reading pages.
- **Palette:** lavender `#A894D8`, bronze `#D4B899`, charcoal `#121216`, mist `#F8F9FD`.
- **Type:** Cinzel (engraved labels), Pinyon Script (display), Cormorant Garamond (body),
  Caveat (handwritten accents).
- **Motion:** stroke draw-on animations, neumorphic hover/press states, animated card fan,
  floating mascot — all respecting `prefers-reduced-motion`.

---

## Tech

| | |
|---|---|
| Markup/logic | A single `index.html` — HTML5 + vanilla JS |
| Styling | Tailwind CSS (CDN) + custom CSS design tokens |
| Icons | Inline SVG `<symbol>` set + Font Awesome (CDN) |
| Fonts | Google Fonts (CDN) |
| Assets | `mascot.png` (the mascot illustration) |

Everything except `mascot.png` is self-contained in `index.html`. CDN links require an
internet connection on first load.

---

## Status

Prototype / design exploration — **not production code**. Interactions are simulated
(no real readings, accounts, or persistence). Intended to align on look, feel, and flow
before engineering.

## Next steps (proposed)

1. Port the design system into a real **Next.js + Tailwind** app.
2. Extract the components into a shared **design system** (Claude Design / Storybook).
3. Wire up the first real tool end-to-end (The Book of Answers), then Tarot.
