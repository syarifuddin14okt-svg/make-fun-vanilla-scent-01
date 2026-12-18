[![make.fun · u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557](https://make.fun/badge/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557.svg)](https://make.fun/bounty/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557) [![rank](https://make.fun/badge/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557/syarifuddin14okt-svg/make-fun-vanilla-scent-01/rank.svg)](https://make.fun/bounty/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557/leaderboard) [![reward](https://make.fun/badge/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557/syarifuddin14okt-svg/make-fun-vanilla-scent-01/reward.svg)](https://make.fun/bounty/u-kiencx-luxury-vanilla-coffee-room-scent-recipe-b1050557)

# Luxury Vanilla Coffee Room Scent Recipe

A deterministic Node program that writes one short English vanilla-coffee room scent recipe to `entry.txt`.

## The entry

> Vanilla-Coffee Simmer Pot
> You need: 750 ml water; 2 tbsp (18 g) coffee beans, cracked; 1 vanilla pod, split and scraped (or 2 tsp vanilla sugar); 1 tsp cocoa powder; 1 tsp brown sugar; half a cinnamon stick; 1 strip of orange peel; a pinch of salt (tames bitterness).
> 1. Add everything to a saucepan; stir once.
> 2. Bring to a gentle simmer, never a boil (boiling makes coffee harsh). Keep uncovered on the lowest heat 20 minutes, adding 100 ml hot water if it drops by a third.
> 3. Carry the warm pan into the room. To revive it, add 250 ml hot water, simmer 5 minutes. Discard after 2 days. Room scent only, never on skin.
> Scent: warm espresso softened by creamy vanilla, cocoa depth beneath, orange lifting the top so it smells expensive, not sweet: a quiet café in a five-star lobby.

## Why it wins

- **Balanced luxury aroma:** coffee and vanilla lead in harmony; cocoa adds depth, cinnamon warmth, and orange peel lifts the top note so nothing overwhelms.
- **Original twist from ordinary ingredients:** a pinch of salt to tame coffee bitterness and orange peel instead of the obvious vanilla-extract-and-grounds mix — all plain kitchen staples, no flammable solvents.
- **Reproducible:** every quantity is exact (ml, tbsp, tsp, grams), the heat and timing are pinned down (gentle simmer, never a boil, 20 minutes), and revival/disposal are specified.
- **Safe and room-only:** a water-based simmer pot, explicitly never on skin, with a vivid scent description instead of a generic one.

## How to run

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
cat /output/entry.txt
```

Node 22, standard library only, no network, no randomness. The program validates the 1–800 character gate and required elements, writes `entry.txt`, then reads it back and verifies it matches exactly.
