# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-110.c

## Purpose
Compile-time warning regression involving loops, gotos, mixed-width modulo, and a guaranteed division by zero on `_BitInt` values.

## Important APIs/Data Structures
Globals `_BitInt(127) a` and `_BitInt(511) b`, function `foo(_BitInt(31) c)` with a `do/while`, label `again`, `c %= b`, and `a /= 0` expecting a warning.

## Control Flow
The function loops through `c %= b`, falls through to a guaranteed `a /= 0`, adjusts `c`, and jumps back to `again`.

## Dependencies
Requires `bitint575`, `-O -finstrument-functions -fnon-call-exceptions`.

## Integration Points
Exercises warning emission and CFG robustness in optimized, instrumented code containing wide integer ops and an explicit zero divisor.

## Risks
The unusual control flow can hide the zero-divisor path from simplistic analyses. This test ensures the warning still appears and compilation remains stable.

## Test/Build Signals
Compile-only signal with an expected `division by zero` warning.
