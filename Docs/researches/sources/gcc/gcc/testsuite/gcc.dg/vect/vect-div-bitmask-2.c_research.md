# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-div-bitmask-2.c

## Purpose
This GCC vector testsuite file exercises division-by-bitmask simplification in `tree-vect`.

## Important APIs/data structures
Compile-time parameters come from macros such as N, TYPE. Attributes affecting code generation include noipa, noinline, optimize("O1", noipa, noinline, optimize("O3". `tree-vect.h` supplies `check_vect()` and the target-capability scaffolding used across GCC vector tests.

## Control flow
The file contains 1 `for` loop; representative headers are int i = 0; i < n; i+=1.

## Dependencies
Direct includes: <stdint.h>, "tree-vect.h", "vect-div-bitmask.h". Target prerequisites: vect_int. This case depends on the shared `vect-div-bitmask.h` driver for runtime result comparison.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for division-by-bitmask simplification. Non-trivial helper call sites include optimize, fun1, fun2. Rather than exposing a library API, success is wired into compiler pass dumps and target feature predicates.

## Risks
The primary risk is behavioral drift in vectorizer profitability, legality checks, or dump output that changes whether the loop is recognized.

## Test/build signals
Primary harness mode is `compile`.
