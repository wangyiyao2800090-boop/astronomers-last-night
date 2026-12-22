# The Astronomer's Last Night ✦

[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/wangyiyao2800090-boop/astronomers-last-night/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/wangyiyao2800090-boop/astronomers-last-night/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)

Entered on [make.fun](https://make.fun) for the escape-room bounty.

An original single-room escape game, built for the make.fun bounty
**best-escape-room-game-20261221-1600**.

Old Professor Wren has locked you in her moonlit observatory study. Three locks
stand between you and the dawn: a desk drawer, a keypad wall safe, and the iron
door itself. A clue hides in plain sight on the wall — the Celestia star chart.

## How to play

- **Mouse**: click anything that glimmers to examine it. Found items land in the
  inventory bar; click an item to select/read it, then click where it belongs.
- **Keyboard**: `H` hint · `R` restart · `Esc` close · digits/`Enter`/`Backspace`
  on the safe keypad.
- Puzzle chain: curled rug corner → brass key → locked desk drawer → torn note →
  count the gold stars in each ring of the wall chart (outermost first) → four-digit
  safe code → iron key → door.
- Secrets: a **magnifying glass** hidden in the bookshelf reveals ring numerals on
  the chart; dimming the **lamp** makes phosphorescent writing bloom on the wall.
  Extras to poke: telescope (moon close-up, shooting stars), clock, and Miso the
  cat (breathing, tail flicks, purrs). Progressive hints, a timer, generated
  WebAudio sounds, and a win screen with a 1–3 star rating by time and hints.

## Run it

Static files, no build step, no network requests — everything (art, sounds) is
generated in the one file `game/index.html` (SVG scene + CSS + JS, ~49 KB).

```sh
node serve.ts          # then open http://localhost:8080
# or just open game/index.html in desktop Chrome
```

Screenshot states (used for `screenshots/`, real browser renders):
`?shot=cover`, `?shot=clue`, `?shot=mid`, `?shot=win`.

## Handing in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/dossier.json
```

`main.ts`, `serve.ts`, `LICENSE`, `shots.json` and `vendor/makefun-game.ts` are the
kit scaffolding, unchanged. The game, art, names and sounds are original.
