[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/taufan98/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/taufan98/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
# The World in One Day — 3 December 2026

This entry sums up the world news of Thursday 3 December 2026 in a single
newspaper-front-page image, built for make.fun competition
[news-image-20261203](https://make.fun/bounty/news-image-20261203).

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

The program copies `entry.png` to `out/entry.png`. It needs Node 22 and
nothing else.

## The image

A newspaper front page, "THE WORLD IN ONE DAY — THURSDAY, 3 DECEMBER 2026",
covering the day's biggest stories:

- **Kim in Beijing** — Kim Jong Un arrives by armoured train for his first
  state visit to China, at Xi Jinping's invitation.
- **Epstein files bill** — the US Senate passes a second Epstein files
  transparency bill unanimously; it now heads to Trump.
- **Alaska quake 7.5** — a magnitude 7.5 earthquake near Alaska's Aleutian
  Islands, with a tsunami warning issued.
- **Outposts demolished** — Israel's military demolishes six Jewish settler
  outposts in the West Bank, a rare crackdown.
- **World Cup final set** — Spain v Argentina.
- **Mexico quake 6.8** — a magnitude 6.8 earthquake rattles southern Mexico.
- **Footer ticker** — Myanmar bus crash kills at least 24; an Israeli strike
  on a Gaza clinic kills two MSF staff; Salesforce shares fall 10% on weak
  guidance.

## The program

`main.ts` (Node 22, standard library only) copies `entry.png` to
`/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png` outside the grader's
container). It makes no network requests and is fully deterministic: the same
input bytes always produce the same output bytes. It also prints a warning to
stderr if the picture is past the gate's limits (1 MiB, 1024x1024) — the
included `entry.png` is within them.

## License

MIT — see [LICENSE](LICENSE).
