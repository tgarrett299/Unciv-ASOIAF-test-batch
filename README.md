# Westerlands — Unciv prototype

This is an **extension mod prototype** for Unciv, not a standalone/base ruleset. It adds one civilization and two replacements while relying on the game's built-in ruleset for everything else.

## Included

- Westerlands civilization, led by Tywin Lannister, with Hills start bias.
- +2 Gold from every Mine (implemented as a civilization unique).
- 20% lower Gold cost when purchasing Military units (implemented as a civilization unique).
- Westerland Man-at-Arms replaces Longswordsman: 150 Production, 23 Strength, 2 Movement, Steel, Iron, upgrades to Musketman.
- The Rock replaces Palace and retains Palace's standard capital-indicator unique and base yields, with +5 additional Gold.

## Deliberately not included yet

- The additional +3 Gold from Mines on Strategic or Luxury resource tiles. The current public unique reference documents Mine yield bonuses and resource filters separately, but I have not confirmed a safe, exact native syntax for this combined condition. It is recorded as a test item rather than inserting a guessed unique that could produce parser warnings or silently fail.
- The Rock's intended +20% City Strength from defensive buildings. This is a civilization-wide conditional scaling effect, not a flat Palace stat. It needs a separate mechanics check before adding it.
- A fixed 400 Gold purchase price for the Man-at-Arms. The unit JSON schema exposes Production `cost` and a `hurryCostModifier`, but no direct flat Gold price field. Purchase price is calculated by the game. We will test the resulting price and decide whether the intended 400 is achievable without custom code.
- Custom icons, sprites, models, or sound files. This prototype intentionally adds no art assets. It is intended to use the game's existing art. The unique unit's sprite fallback to the Longswordsman appearance must be verified in-game; if Unciv does not automatically fall back to the replaced unit's sprite, we will investigate a non-redistributive way to reference the built-in art rather than generate new art.

## Installation / test

1. Copy the `jsons` folder into the root of the Unciv mod repository (alongside the repository's existing `Images` folder, if created from the official template).
2. Do not replace or delete the template's existing files.
3. In Unciv, download the repository as a mod, or install the local mod folder on desktop.
4. Select the Westerlands in a new game and check the mod validation screen/log before starting.
5. Verify the civilization loads, Mine yields, unit replacement, Palace replacement, purchase discount, and map sprite.

This is a first-pass JSON prototype. It has been syntax-validated, but has **not** been loaded or playtested in Unciv yet.
