# Dremo — agent guide

A calm screen for a TV nobody is watching: clocks and ambient scenes with synthesized sound, for Google TV and Android TV. Open source (MIT), on Google Play.

Read first: `README.md` (Develop section), `CONTRIBUTING.md`, `docs/ROADMAP.md`.

## Check your work

```
./check.sh          # :app:testDebugUnitTest, :app:lintDebug, :app:assembleDebug
./check.sh usage    # prints telemetry=none
```

Needs JDK 17 or newer and the Android SDK (`local.properties`, gitignored). Run `./check.sh` before you push.
`git config core.hooksPath .githooks` once per clone turns on the repo's commit and push hooks.

## Layout

One Gradle module, `app/`. Kotlin sources are in `app/src/main/kotlin/com/fabriquefutur/dremo/`:

- `core/` — pure logic: clock text, night dim, pixel shift, scenes, sleep timer. Unit tests in `app/src/test`.
- `scene/` — one file per ambient scene (aurora, fire, lava, ocean, rain, stars) and `SceneFactory.kt`.
- `audio/` — `Synth.kt` and `AudioEngine.kt`. All sound is generated in code.
- `clock/`, `ui/`, `data/`, `weather/` (Open-Meteo), `dream/` (the screensaver `DreamService`).
- `docs/` — `ROADMAP.md`, `privacy.md`, `PLAY-STORE.md`, `play/` (store listing and screenshots).
- `tools/make-banner.swift` redraws the store graphics (macOS).

## Conventions

- Every picture and sound is made in code. Do not add video, audio or image assets.
- Scenes keep a modest particle count so a low-end TV holds 30 fps.
- The only network call is the optional weather lookup. No analytics, no ads, no accounts.
- Everything committed is in English. Exception: `app/src/main/res/values-es`, `values-ru` and `docs/play/listing/<lang>/` stay in their language. Never translate them.
- Add a new UI string to `values`, `values-es` and `values-ru` together.

## Do not touch

- `docs/readme/*.svg` — drawn from `docs/readme/spec.json`. Edit the spec, not the SVGs.
- `.github/made-by.svg`, `.github/egg/xmas.svg` and the `Made by` footer in `README.md`.
- `app/src/test/resources/fixtures/*.json` — recorded API answers. Change them only with their parser test.
- `.githooks/` — written by a tool. Never bypass hooks with `--no-verify`.
- Signing files, `*.jks`, `*.keystore`, `local.properties`. Never commit a key or a secret.
- `docs/PLAY-STORE.md` and `docs/play/` are the store answers. Change them only with the feature they describe.

## Pull requests

Open a pull request; the owner merges. One logical change per PR. Merge commits, never squash. Never force-push.
