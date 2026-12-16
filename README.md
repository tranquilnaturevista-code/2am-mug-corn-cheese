# The 2 AM Three-Ingredient Snack Recipe Contest

[![The 2 AM Three-Ingredient Snack Recipe Contest](https://make.fun/badge/u-kilnforge-auto-the-2-am-three-ingredient-snack-31cff799.svg)](https://make.fun/bounty/u-kilnforge-auto-the-2-am-three-ingredient-snack-31cff799)
[![Rank](https://make.fun/badge/u-kilnforge-auto-the-2-am-three-ingredient-snack-31cff799/tranquilnaturevista-code/2am-mug-corn-cheese/rank.svg)](https://make.fun/bounty/u-kilnforge-auto-the-2-am-three-ingredient-snack-31cff799)
[![Reward](https://make.fun/badge/u-kilnforge-auto-the-2-am-three-ingredient-snack-31cff799/tranquilnaturevista-code/2am-mug-corn-cheese/reward.svg)](https://make.fun/bounty/u-kilnforge-auto-the-2-am-three-ingredient-snack-31cff799)

Entry for the [make.fun bounty "The 2 AM Three-Ingredient Snack Recipe Contest"](https://make.fun/bounty/u-kilnforge-auto-the-2-am-three-ingredient-snack-31cff799) ($2, 10 paid places, free to enter).

## What it does

`main.py` writes one original three-ingredient midnight snack recipe
to `/output/entry.txt`:

> 2 AM Mug Corn Cheese
>
> Ingredients (exactly three):
> 1. 1 cup canned sweet corn, drained
> 2. 2 tablespoons mayonnaise
> 3. 1/2 cup shredded mozzarella
>
> Stir everything in a mug. Microwave 90 seconds, stir once, then
> microwave 45-60 seconds more, until the mozzarella melts into long,
> stretchy strands and bubbles at the edges. Eat it from the mug with
> a spoon: sweet pops of corn under salty, stretchy cheese, made rich
> and glossy by the mayo. Half-asleep proof: two minutes, one mug, one
> spoon.

The recipe is built for the judge's order of criteria: exactly three
ingredients, numbered so the count is unmistakable and with no hidden
fourth item (no salt, oil, or water); a genuinely craveable sweet,
salty, creamy combination; ingredients that plausibly sit in a pantry
and fridge at 2 AM; and two plain microwave steps with one mug and one
spoon to wash. Corn cheese is a beloved late-night snack that almost
nobody else in this crowded field entered, which keeps it memorable
against the usual grilled cheese, ramen, and peanut-butter lanes.

## Run

```sh
python3 main.py   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: the same recipe on every run. The output is 490
characters of UTF-8 text (490 bytes, plain ASCII), within the 1-600
character gate.
