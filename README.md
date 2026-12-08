# Черга — public files

«Черга: відключення світла» shows the hourly power-outage schedule of your sub-queue for 21 Ukrainian grid
operators (20 regions): home screen widgets, notifications before outages, several places, and the sub-queue found by
address. iOS 17+ and Android; the app UI is in Ukrainian. Source code is private.

- **iOS:** App Store (app id 6834474632; 1.12.0 submitted for review on 2026-11-14), TestFlight for testers.
- **Android:** Google Play closed testing — join at https://play.google.com/apps/testing/io.github.zamsh.svitlo
  (or the [testing page](https://zamsh.github.io/Svitlo_releases/join-testing.html)).

This repository holds what the apps and the store listings link to:

- `docs/` — served by GitHub Pages at https://zamsh.github.io/Svitlo_releases/: the landing page (`index.html`,
  with `sitemap.xml` and images in `img/`), the
  [privacy policy](https://zamsh.github.io/Svitlo_releases/privacy), the
  [support page](https://zamsh.github.io/Svitlo_releases/support) and the Android testing page
- region pages (`/kyiv`, `/dnipro`, …) — built by Jekyll from one data file, `docs/_data/regions.yml`, with the
  layout `docs/_layouts/region.html`; the same file fills the region table on the landing page, the sitemap and the region list in `docs/llms.txt`.
  A new region = one entry in `regions.yml` plus an empty `docs/_regions/<key>.html` (two `---` lines). Write only
  what the apps' code does (`Region`, `RegionRegistry`, the iOS README region table)
- `gpv-index/`, `roe-index/`, `khoe-index/`, `voe-index/` — address → sub-queue indexes for Poltava, Rivne, the Kharkiv
  region and Volyn, which the apps download and search on the device: `index.json` (rows of the operator's
  document and the addresses parsed from them), `meta.json` (source document, its hash and validity),
  `report.json` (validation report of the last build)

The indexes are built in a private repo and committed here; this repo has no workflows of its own. Until
version 1.12.0 the iOS app was also sideloaded through AltStore from this repository; that channel is closed
and its builds are removed (they stay in git history).
