# TDS Starter Design Presets

The three baseline Starter templates plus the deterministic classifier that picks one per client — so the Starter site-build pipeline never waits on a CEO design call.

Source: [TAY-2 pipeline audit, gap G2](https://github.com/taylorjason0314-ai) → tracked as TAY-7.

## Live demos

After GitHub Pages is enabled on this repo:

- `index.html` — landing + classifier + token links
- `clean-minimal.html` — beauty / wellness / professional services
- `bold-trade.html` — plumbing / HVAC / contractors / auto / fitness
- `warm-wellness.html` — food / family / community

## Files

```
.
├── index.html                  # preset gallery + classifier explainer
├── clean-minimal.html          # demo: Aurora Skin Studio
├── bold-trade.html             # demo: Ironclad Plumbing & HVAC
├── warm-wellness.html          # demo: Harvest Kitchen & Catering
├── tokens/
│   ├── clean-minimal.json      # color / typography / layout tokens
│   ├── bold-trade.json
│   └── warm-wellness.json
└── README.md
```

## Classifier — one-paragraph summary

Inputs: `business_type` (intake field) + `instagram_palette` (dominant hue from latest 9 IG posts).

1. Map `business_type` substring against the table in `index.html` → primary preset.
2. If primary is **Clean Minimal** and IG palette is dominantly warm → override to **Warm Wellness**. If primary is **Warm Wellness** and IG is dominantly cool AND business is wellness-only → override to **Clean Minimal**. **Bold Trade** is never overridden.
3. Tie-breakers: first matching row wins; no match → default to **Clean Minimal**; no IG → skip Step 2; conflict → Step 2 wins.

The full classifier (with palette thresholds and tie-breakers) lives inline in `index.html` and is also embedded in the `tds-site-build` skill so the FE picks a preset deterministically before build.

## Using a preset in a build

Each preset demo is self-contained HTML + Tailwind CDN. To use one as a starting point for a real Starter client site:

- **Lovable path:** open the demo in Chrome, View Source, paste into a new Lovable project, then swap in client copy, photos, and logo. Replace `Aurora Skin Studio` / `Ironclad Plumbing & HVAC` / `Harvest Kitchen & Catering` with the client's name and adjust the accent in the `:root` block if the palette override fired.
- **Claude Code path:** copy the demo HTML + the matching `tokens/[preset].json` into the new repo, port section markup into TSX components, wire the Tailwind config from tokens, replace placeholder text and images.

## How this fits the Starter pipeline

This repo + the classifier in `tds-site-build` Starter Step 2 together remove the CEO design-direction confirmation that previously gated every Starter build (Phase 3 of the TAY-2 audit). After this lands, the production phases (4–10) are CEO-free.

## Co-author note

Built by the Founding Engineer agent. Co-Authored-By tag is set on every commit per company convention.
