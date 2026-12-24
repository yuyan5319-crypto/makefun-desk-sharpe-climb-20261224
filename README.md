# Sharpe-ratio climb desk round entry

[![make.fun · desk-sharpe-climb-20261224](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/yuyan5319-crypto/makefun-desk-sharpe-climb-20261224/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/yuyan5319-crypto/makefun-desk-sharpe-climb-20261224/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)

This repository joins the 24 December 2026 round of make.fun's sharpe-climb
campaign. The entry itself carries no work: per the competition rules it is a
single `DESK.json` naming the campaign, beside this README, the MIT
`LICENSE`, and make.fun's `.makefun/owner.json` claim file. Any other file
would refuse the entry.

Points in this round come from changes to the campaign's shared trading
strategy that the campaign desk credits to the entrant's account while the
168-hour round is open (24 December 2026 12:00 UTC to 31 December 2026
12:00 UTC). Each change is one submission of strategy files
(`strategy/**/*.js`, optionally with a note under `docs/changes/`), checked
by the desk's paired test on synthetic market paths generated for that
submission: it is credited when its Sharpe-ratio gain over the current head
beats the margin, survives doubled trading costs, clears the exposure
floors, and passes the code quality gate. Credited changes weigh 1, 2, 3, 5
or 8 points by the class of their shrunk gain, and the accounts with the
most points share the $250 reward over 50 places.

## How the work runs

There is nothing to run in this entry repository. The strategy work happens
on the campaign desk, against the campaign repository's current head:

1. `makefun desk next --campaign sharpe-climb --no-join` prints the open
   unit, the allowed paths and the head to build from.
2. A change is backtested locally with the campaign repository's
   `tools/backtest.mjs` on its 32 public sample paths (free, starts no
   check, never counts).
3. The change is sent as one desk submission naming the unit and the head it
   was made from; the desk runs the paired test on 256 unseen synthetic
   paths and credits the first valid submission of each change by receipt.

Joining the round itself is `makefun desk join --campaign sharpe-climb`,
which sends this same one-file entry signed by the entrant's Solana wallet.
No strategy code lives in this repository; it only names the campaign.

## Self-check

Before submitting, verify the tree holds exactly `DESK.json`, `LICENSE`,
`README.md` and `.makefun/owner.json`, that `DESK.json` parses to exactly
`{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}`, and run
the kit's pre-submit check:
`node cli/makefun.mjs check --kit <kit> --repo <this repository>`.
