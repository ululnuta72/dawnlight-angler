# Dawnlight Angler

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/ululnuta72/dawnlight-angler/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/ululnuta72/dawnlight-angler/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Dawnlight Angler is one quiet day of fishing on a mountain lake, dawn to dusk in three minutes. Aim your cast, charge the throw, watch the bobber while a fish circles the bait, strike the instant it plunges, then reel against a living tension meter — hold to gain line, ease off when the fish surges, and keep the bar out of the red or the line snaps. Seven species swim at different depths, from silver minnows in the shallows to dusk catfish and the rare golden carp in the deep water, and every catch is weighed, valued and written into the day's catch log. Coins buy a longer rod, a shinier lure and braided line at the dock shop before the light runs out.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080. No build step, no network: one static HTML file, canvas painting and synthesised audio.

- Aim with A/D, arrow keys or the mouse
- Hold SPACE or mouse to charge the cast, release to throw
- Strike with SPACE / click the moment the "!" pops
- Hold to reel, release when the fish surges; watch the tension bar
- B: dock shop (keys 1–3 buy rod / lure / line upgrades)

## Layout

- `game/index.html` — the whole playable game (scene, species, fight, log, shop)
- `main.ts` — hand-in program that copies `game/` and `screenshots/` and writes `dossier.json`
- `screenshots/` — browser renders from the game's `?shot=` scenes in `shots.json`

Licensed under the MIT License.

## Screenshots

![Reeling in an Ember Koi against the tension meter](screenshots/1-fight.jpg)

![Watching the bobber while a trout circles the bait](screenshots/2-cast.jpg)

![Catch card and the day's catch log](screenshots/3-catch.jpg)

![The dock shop: rod, lure and line upgrades](screenshots/4-shop.jpg)
