# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/sse4_1-round2.h

## Purpose
This header is the reusable SSE4.1 rounding driver for intrinsics that combine two vector operands while still depending on the active floating-point rounding mode. It iterates over the shared test table and validates each produced lane against the expected answers stored beside the inputs.

## Important APIs/Data Structures
The central API surface is the `ROUND_INTRIN` macro, which the including `.c` file binds to a specific SSE4.1 intrinsic before pulling this driver in. The driver depends on `data` and, in the mode-sensitive variant, the `answers*` tables exported by the including translation unit. `fegetround` and `fesetround` are part of the observable contract because the driver saves and restores the process rounding mode around the checks.

## Control Flow
The driver mirrors the single-input variant but passes both `value1` and `value2` into `ROUND_INTRIN`. The nested loops are ordered as rounding mode first and data row second, which makes failures local to a specific mode/data combination before the saved mode is restored.

## Dependencies
Direct includes are `fenv.h`, `smmintrin.h`, and `sse4_1-check.h`.

## Integration Points
The header is designed for inclusion, not standalone compilation. The surrounding `.c` file supplies `TEST`, `VEC_T`, `FP_T`, `ROUND_INTRIN`, and the `data` or `answers` tables, and this header contributes the reusable verification loop that turns those definitions into one runnable DejaGnu test.

## Risks
Rounding-mode tests mutate global floating-point environment state, so a missing restore or target-specific fenv quirk would create cross-test contamination or false negatives. Conversion and rounding checks are sensitive to boundary values, tie handling, and the difference between current-direction and explicit rounding modes.

## Test/Build Signals
This header carries no standalone `dg-*` directives. Its build/run signals come indirectly from the sibling `.c` files that include it into DejaGnu-managed translation units.
