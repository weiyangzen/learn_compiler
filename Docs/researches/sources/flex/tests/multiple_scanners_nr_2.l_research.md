# Research: sources/flex/tests/multiple_scanners_nr_2.l

## Purpose
This file defines the second non-reentrant C scanner for the coexistence test. It uses a distinct prefix and different token codes so the two generated scanners can be linked together and driven independently.

## Important APIs / Data Structures
Important pieces are `%option header="multiple_scanners_nr_2.h"`, `%option prefix="S2_"`, start conditions `OFF` and `ON`, and return codes `3` through `7`.

## Control Flow
The scanner mirrors the structure of scanner 1: `on` and `off` push states from `INITIAL`, other characters return a neutral code, and a single following character in the `ON` or `OFF` state pops back to `INITIAL`.

## Dependencies
It depends on `config.h`, generated prefixed non-reentrant scanner machinery, and the shared main harness.

## Integration Points
Its generated symbols and header are paired with `multiple_scanners_nr_1.l` inside `multiple_scanners_nr_main.c`, where both scanners are run interleaved.

## Risks
The scanner is simple and relies on the harness to expose interference between the two generated modules. It does not itself verify that the different token-code space is respected.

## Test / Build Signals
Passing behavior means this scanner and the first prefixed scanner can both compile, link, scan separate buffers, and finish cleanly in one process.
