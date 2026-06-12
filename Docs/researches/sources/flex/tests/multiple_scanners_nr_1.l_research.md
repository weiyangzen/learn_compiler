# Research: sources/flex/tests/multiple_scanners_nr_1.l

## Purpose
This is the first non-reentrant C scanner in the multi-scanner coexistence test. It checks that prefixed classic scanners can live in one executable without symbol or state collisions.

## Important APIs / Data Structures
Important features are `%option header="multiple_scanners_nr_1.h"`, `%option prefix="S1_"`, start conditions `ON` and `OFF`, and stack APIs `yy_push_state` / `yy_pop_state`. The scanner returns integer codes instead of producing textual output.

## Control Flow
In `INITIAL`, `on` pushes `ON` and returns `10`, `off` pushes `OFF` and returns `11`, and any other character returns `12`. In the secondary states, the next character pops the state and returns `13` or `14`.

## Dependencies
It depends on `config.h`, generated prefixed non-reentrant scanner code, and the shared harness in `multiple_scanners_nr_main.c`.

## Integration Points
The generated header is consumed by the main program, which also links this file with `multiple_scanners_nr_2.l` and drives both scanners against in-memory strings simultaneously.

## Risks
There are no local assertions on returned values, so some semantic errors could escape if both scanners still terminate normally. The test is focused on coexistence, not deep lexical correctness.

## Test / Build Signals
The main signal is successful linkage and concurrent runtime operation with the second scanner, ending in `TEST RETURNING OK.`.
