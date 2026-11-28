# Tidelab site

Static pages for Tidelab and its apps, served by GitHub Pages from the `main` branch (root folder).

- `/` Tidelab home, `/decklet/` with `privacy/`, `support/`, `terms/`, `/backup/` with `privacy/`, `terms/`.
- `/chordcard/` presents ChordParcel, with `privacy/` and `support/`. The stable slug matches the app's current links; the public copy is in `chordcard.json`. It states the app is in development until a separately approved public release.
- `/jpegceiling/privacy/`, `/jpegceiling/support/` and their `/jpegceiling/ru/` equivalents: JPEGCeiling privacy/support in EN/RU, sourced from `jpegceiling.json`. These help pages make no public-release announcement.
- `/countsession/privacy/` and `/countsession/support/`: CountSession privacy/support in English, sourced from `countsession.json` and checked against its internal candidate. Support states that the app is in development; these pages do not announce an app release.
- `/srtcheck/privacy/`, `/srtcheck/support/` and their `/srtcheck/ru/` equivalents: SRTPatch privacy/support in EN/RU, sourced from `srtcheck.json` and checked against audited app source facts. The stable technical slug is `srtcheck`; both page types state that the app is in development. The policy distinguishes app processing, file providers, Gmail support and GitHub Pages hosting.
- `/needohlist/` with `support/`, `terms/` and `privacy/`: NeeDoh Collection product, support, purchase terms and privacy, sourced from `needohlist.json`. The stable slug stays `needohlist` to match the app's links. Each English page is the public route; all four pages also carry a Russian section (`lang="ru"`) reached by the `Русский` link. The product, support and terms pages state that the app is in development and carry the trademark disclaimer; the privacy page keeps the accepted English policy text and adds its Russian translation. No announcement, beta link or App Store link is published.
- English only for now: `/decklet/ru/` and `/decklet/de/` are still built and served, but no page links to them and there is no language switch.
- Build: `python -I -X utf8 build.py` (standard library only) writes every page, also with `{{PLACEHOLDERS}}`, for a local look.
- Publish: `python -I -X utf8 build.py --release`, check, commit, push `main`. `--release` fails while a `{{PLACEHOLDER}}` is left (values in `config.json`) and leaves the Decklet pages out while `operator_name` is not set.
- No scripts, cookies, analytics, web fonts or content from other sites. Colours follow the Decklet palette, light and dark.
- Icons: `assets/tidelab.svg` and `assets/backup-icon.svg` are original drawings; `assets/decklet-icon-*.png` is the Decklet app icon. All © Tidelab.

Use-case guides: `/decklet/import-csv/`, `/decklet/offline-flashcards/`, `/decklet/exam-flashcards/`.
The latter two have their editorial source in `use_cases.json`. All include a five-card CSV.
Optional `campaign_provider_token` in `config.json` must be the numeric `pt` copied from a real App Store Connect campaign link. Without it, guides use the plain App Store URL and no channel variants are built. With it, `build.py --release` gives each guide a `wf1<csv|offline|exam>site` campaign; `/from-bluesky/` and `/from-mastodon/` variants use `bsky` and `masto` instead of `site`. Variants have canonical links to their guide and `noindex,follow`. Query strings alone do not select a campaign. No visitor measurement is added by this mechanism. If disabling a previously configured token, remove the six generated channel `index.html` files before publishing so old campaign routes cannot remain active.
