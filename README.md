# cards-for-agents-frontend

Marketing / landing page for **Cards for Agents** — a money layer for autonomous agents. Virtual cards with signed mandates, MCP-native.

Static HTML/CSS/JS, no build step.

## Run locally

Any static server works. For example:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Or just open `index.html` directly in a browser — the background video is hosted remotely, so you need an internet connection either way.

## Structure

```
index.html     — page markup + inline JS (mandate flow, live feed ticker, hero typing effect)
styles.css     — all styles (glass surfaces, palette/mode/density tokens, animations)
```

## Interactive tweaks panel

A tweaks panel (bottom-right) lets you preview variants without touching code:

- **Palette** — Green (mint) · Cyan · Mono
- **Mode** — Dark · Light
- **Density** — Airy · Default · Dense
- **Hero copy** — 4 headline variants

State is held in `body[data-*]` attributes; CSS keys off those. See the `TWEAK_DEFAULTS` object in `index.html` to change the initial state.

## Sections

1. **Hero** — headline + waitlist + animated `mandate.json` code block
2. **Primitives** — four-node authorization flow diagram (SVG paths laid out dynamically to match DOM) + Card / Mandate / MCP tool / Receipt cards + 3-step T+0/T+2/T+10 panel
3. **Anatomy of a mandate** — issued card + live auth feed (rolling ticker) + annotations
4. **Features** — 6-up grid
5. **CTA** + **Footer**

## Notes for future editing

- The mandate flow SVG edges are recomputed on resize / font-load so the curves always land on the right node edges. Logic is in `index.html`, inside the `mandateFlow` IIFE.
- The live authorizations feed cycles every 2–4s with randomized entries from a fixed pool. Paused while the tab is hidden.
- Respects `prefers-reduced-motion` for the hero typing effect and feed ticker.

## Credits

Design prototype produced with [Claude Design](https://claude.ai/design), then hand-tuned.
