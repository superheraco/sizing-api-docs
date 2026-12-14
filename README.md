# Superhera Sizing API docs

Published at https://docs.superhera.co via GitHub Pages.

- `openapi.json` — the OpenAPI spec, generated from the portal (`php artisan l5-swagger:generate`, then copy `storage/api-docs/api-docs.json` here with `servers` set to production).
- `index.html` — renders the spec with [Scalar](https://scalar.com). No build step.
- `CNAME` — custom domain for Pages.

To update: regenerate the spec in the portal, replace `openapi.json`, commit to `main`.
