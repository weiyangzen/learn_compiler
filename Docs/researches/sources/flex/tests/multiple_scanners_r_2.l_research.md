# Research: sources/flex/tests/multiple_scanners_r_2.l

## Purpose
This is the second reentrant C scanner in the coexistence test. It pairs with `multiple_scanners_r_1.l` to validate that two separately prefixed reentrant scanners can be active at once.

## Important APIs / Data Structures
Important elements are `%option header="multiple_scanners_r_2.h"`, `%option prefix="S2_"`, `%option reentrant`, start conditions `OFF` and `ON`, and token codes `3` through `7`.

## Control Flow
The scanner starts in `INITIAL`, pushes one of two states on `on` or `off`, returns neutral codes for other characters, and pops back after consuming one character in a secondary state.

## Dependencies
It depends on `config.h`, reentrant flex support, and the shared main harness.

## Integration Points
The file integrates with `multiple_scanners_r_main.c`, which creates an independent `yyscan_t` for each scanner module and interleaves their execution.

## Risks
As with other coexistence scanners, local lexical behavior is intentionally simple, so only scanner-isolation bugs are meaningfully targeted.

## Test / Build Signals
Success means this scanner’s prefixed reentrant API coexists cleanly with scanner 1 and both complete with the harness’s final OK signal.
