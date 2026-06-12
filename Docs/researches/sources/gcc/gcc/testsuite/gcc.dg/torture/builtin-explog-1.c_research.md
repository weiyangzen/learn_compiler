# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-explog-1.c

## Purpose
Validates a large set of algebraic identities connecting `exp`, `exp2`, `exp10`, `pow10`, `log`, `log2`, `log10`, `sqrt`, `cbrt`, and `pow`. The goal is to ensure GCC folds these builtins consistently under `-ffast-math`.

## Important APIs/Data Structures
The file defines high-precision `M_E` constants and tolerance macros `PREC`, `PRECF`, and `PRECL`. Macro families such as `LOG_1`, `LOGEXP_SAME`, `SQRT_EXP`, `LOG_POW`, `POW_EXP`, `EXP_0`, `EXP_INT`, `EXPLOG_SAME`, and `DIVEXP` generate the identity checks inside `test`.

## Control Flow
`test` expands dozens of `if (...) link_failure_*()` guards, each expressing a foldable identity or approximate expected value. `main` does not call `test`; the link-only design means the instantiated function body is enough to force the optimizer to prove or fail the identities.

## Dependencies
The file depends on `-ffast-math`, prototypes for the relevant math functions, and unresolved `link_failure_*` symbols. It also uses tolerance ranges for approximate comparisons where exact equality is unrealistic.

## Integration Points
This is a middle-end constant-folding regression for algebraic math simplification. It checks that builtin knowledge lines up across multiple transcendental function families and their type variants.

## Risks
Many identities only hold under relaxed floating-point assumptions, so the test is tightly coupled to `-ffast-math`. Approximate comparisons reduce brittleness but can still be sensitive to implementation details or precision differences.

## Test/Build Signals
`dg-do link` with a skip at `-O0` identifies this as an optimization-dependent link test. Success means GCC eliminates all `link_failure_*` paths by folding or simplifying the builtin expressions.
