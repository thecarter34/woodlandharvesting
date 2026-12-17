---
workflow: v1
name: Woodland Harvesting
type: prospect
status: MOCKED
next: 'Mockup built in site/; no pitch drafted - decide: pitch or drop'
blocker: none
last_touched: '2026-11-10'
repo: /workspace/clients/woodland_harvesting
deploy: —
slug: woodland_harvesting
---

# Woodland Harvesting — client record

## Context

Mockup site for Woodland Harvesting. Records live in this repo; the published site lives under `site/`.

## Site layout migration (2026-11-10)

Converted to the `site/` standard: site files under `site/`, records at the repo root.
No Cloudflare Pages project exists for this client yet. When one is created: set `root_dir=site`,
leave the build command blank, and deploy from this repo.
