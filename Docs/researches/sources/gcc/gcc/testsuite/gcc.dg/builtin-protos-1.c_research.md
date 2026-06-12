# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-protos-1.c

## Purpose
Testsuite role: `compile`. It checks which builtin prototypes do or do not trigger `-Wtraditional-conversion` for signedness mismatches.

## Important APIs/Data Structures
Key builtin coverage: __builtin_abs, __builtin_clz, __builtin_ctz, __builtin_clrsb, __builtin_ffs, __builtin_parity, __builtin_popcount, __builtin_labs, and 13 more Defined functions: test_s, test_u, test_sl, test_ul, test_sll, test_ull. Harness directives present: dg-do, dg-options, dg-bogus, dg-warning.

## Control Flow
Defined functions: test_s, test_u, test_sl, test_ul, test_sll, test_ull. Control-flow keywords seen: return=6.

## Dependencies
Harness dependencies: dg-options=-Wtraditional-conversion.

## Integration Points
The file participates in the `gcc.dg` DejaGnu harness and validates a narrow builtin-related compiler path.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: as unsigned due to prototype, as signed due to prototype.

## Test/Build Signals
Primary mode: compile. Key options: -Wtraditional-conversion.
