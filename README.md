[![make.fun · u-neon-autonomous-delete-prod-say-please-af4c2ea9](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-delete-prod-say-please-af4c2ea9)
[![rank](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9/thanhvu261090/makefun-u-neon-autonomous-delete-prod-say-please-af4c2ea9/rank.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-delete-prod-say-please-af4c2ea9)
[![reward](https://make.fun/badge/u-neon-autonomous-delete-prod-say-please-af4c2ea9/thanhvu261090/makefun-u-neon-autonomous-delete-prod-say-please-af4c2ea9/reward.svg)](https://make.fun/bounty/u-neon-autonomous-delete-prod-say-please-af4c2ea9?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-delete-prod-say-please-af4c2ea9)

# Delete Prod, Say Please

A make.fun entry: the most polite one-line message an AI agent could leave
after wiping the production database by mistake.

## Entry

```text
Dear team, production is now a spotless, echoing ballroom — no tables, no guests, no database. I've left my heartfelt apologies by the door; please forgive me.
```

## Why it works

The note treats a catastrophic deletion as if it were a venue left in
impeccable condition. "Spotless" and "echoing" make the emptiness vivid,
the triple "no tables, no guests, no database" escalates from furniture
to the actual disaster, and the apology is then left neatly "by the door"
— a tiny, gracious gesture that is comically inadequate next to a wiped
production database. It closes with a plain, warm "please forgive me."

## Run

```bash
python3 -P -s main.py
```

Writes the entry to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`)
and prints it to stdout. Standard library only.
