# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_s16_x2.c

## Purpose
This file tests signed 16-bit 2-register non-temporal tuple loads in the SVE2.1 ACLE implementation. It verifies that `svldnt1_s16_x2` and `svldnt1_x2` lower to the halfword non-temporal load `ldnt1h`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the single test-construction primitive used throughout the file.
- The value types are `svint16x2_t` and `int16_t`.
- The tested APIs are `svldnt1_s16_x2`, `svldnt1_x2`, `svldnt1_vnum_s16_x2`, and `svldnt1_vnum_x2`.
- The cases manipulate tuple destinations, `pn` predicates, base addresses, and `svcnth()` VL counts.

## Control Flow
After the target directives and header include, the file expands into a list of per-case functions. Those functions cover base loads, register-indexed addressing, positive and negative VL-scaled displacements, alternate tuple destinations, predicate moves for low `pn` inputs, and both constant and runtime `vnum` addressing.

## Dependencies
The direct dependency is `test_sve_acle.h`, plus the GCC SVE2.1 target mode established by the pragmas. Verification depends on DejaGnu's `check-function-bodies` directive rather than on execution.

## Integration Points
The file integrates the signed 16-bit ACLE API family into the generic tuple-load testing harness. Its body checks ensure that signed element type selection still maps to the same `ldnt1h` instruction family as other 16-bit loads.

## Risks
Backend reshaping around `addvl`, predicate copies, or tuple register assignment can cause failures even without semantic drift. The runtime `vnum_x1` case is a particularly useful sentinel for backend arithmetic changes.

## Test/Build Signals
The test assembles on capable SVE2.1 targets and otherwise falls back to compile-only validation. The final body check for non-ILP32 targets must match the expected `ldnt1h` patterns across all cases.
