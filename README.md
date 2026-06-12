# EIN Studio — Architecture Website

A single-page architecture studio website with an editorial luxury aesthetic.

## Design Direction

- **Palette** — Deep charcoal `#0f0f0f`, warm off-white `#f5f0eb`, muted gold `#c9a96e`
- **Typography** — Cormorant Garamond (headings) × DM Sans (body)
- **Aesthetic** — Silence, precision, confidence — Tadao Ando as web designer

## Structure

```
Architecture Ein/
└── index.html    ← Single file: HTML + embedded CSS + embedded JS
```

## Features

- Asymmetric CSS Grid layout throughout
- Sticky navbar (hides on scroll-down, reappears on scroll-up)
- Horizontal scroll project gallery
- Custom gold circle cursor with hover scale
- Reveal animations via IntersectionObserver (pure CSS transitions)
- Responsive — hamburger menu on mobile
- Semantic HTML5 + ARIA labels + WCAG AA contrast
- No frameworks, no build tools — open `index.html` directly

## Sections

1. **Hero** — Full viewport, bold serif claim, animated scroll indicator
2. **Manifesto** — Asymmetric 2-col, philosophy + large year number
3. **Selected Works** — Horizontal scroll strip, 6 project cards
4. **Process** — Numbered steps in staggered vertical layout
5. **Studio** — Split screen portrait + bio & values
6. **Awards** — Text list, wide tracking, hover fade effect
7. **Contact** — Large email address + outlined CTA button

## To preview locally

Double-click `index.html` — or run a local server:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000)
