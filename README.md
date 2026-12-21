World Divided design system — tokens, base, typography, layout, primitives, patterns, fonts, brand.
Consumed by map (Svelte), www (static), app (Rust+htmx). No framework components.
Vendored into each consumer at vendor/design/, pinned by DESIGN_VERSION.
Import css/index.css; use the classes (.btn, .badge, .data-table, .manifest, …).

## Preview
Living specimen: open `index.html` locally, or view the deployed copy at
https://<owner>.github.io/design/ (GitHub Pages, redeployed on every push to main).
The preview is excluded from release tarballs via .gitattributes export-ignore.
