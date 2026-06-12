# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse4_1-round3.h

## Purpose
This header is the most general SSE4.1 rounding test driver in the subset. It exercises explicit `_MM_FROUND_*` mode arguments as well as `_MM_FROUND_CUR_DIRECTION`, mapping each mode to the correct answer table and checking every vector lane.

## Important APIs/Data Structures
The central API surface is the `ROUND_INTRIN` macro, which the including `.c` file binds to a specific SSE4.1 intrinsic before pulling this driver in. The driver depends on `data` and, in the mode-sensitive variant, the `answers*` tables exported by the including translation unit. `fegetround` and `fesetround` are part of the observable contract because the driver saves and restores the process rounding mode around the checks.

## Control Flow
This driver nests three layers: current `FE_*` mode, each data row, and each explicit `_MM_FROUND_*` selector. Inside the innermost loop it chooses the proper expected-answer table, executes `ROUND_INTRIN`, checks each lane, aborts on mismatch, and restores the caller rounding mode after all combinations complete.

## Dependencies
Direct includes are `smmintrin.h`, `fenv.h`, and `sse4_1-check.h`.

## Integration Points
The header is designed for inclusion, not standalone compilation. The surrounding `.c` file supplies `TEST`, `VEC_T`, `FP_T`, `ROUND_INTRIN`, and the `data` or `answers` tables, and this header contributes the reusable verification loop that turns those definitions into one runnable DejaGnu test.

## Risks
Rounding-mode tests mutate global floating-point environment state, so a missing restore or target-specific fenv quirk would create cross-test contamination or false negatives. Conversion and rounding checks are sensitive to boundary values, tie handling, and the difference between current-direction and explicit rounding modes.

## Test/Build Signals
This header carries no standalone `dg-*` directives. Its build/run signals come indirectly from the sibling `.c` files that include it into DejaGnu-managed translation units.
