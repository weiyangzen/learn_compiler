# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-3.c

## Purpose
Checks positive constant folding of a broad scalar math catalog, including exact values, sign-of-zero cases, rough range checks, and multi-argument builtins like `pow`, `hypot`, `atan2`, `fdim`, `fmin`, `fmax`, and `fma`.

## Important APIs/Data Structures
`TESTIT`, `TESTIT_R`, `TESTIT2`, `TESTIT2_R`, `TESTIT3`, `TESTIT_2P`, and `TESTIT_2P_R` form the test DSL. They validate exact scalar results, range-bounded approximations, and paired outputs from `sincos`.

## Control Flow
`main` is the full harness. It conditionally allocates scalar temporaries for `sincos` result propagation under optimization, then walks a long sequence of builtin checks covering inverse trig, trig/hyperbolic, exponential/logarithmic, `cbrt`, error functions, `tgamma`, `pow`, `hypot`, `atan2`, `fdim`, `fmin`, `fmax`, `fma`, and `sqrt`.

## Dependencies
The file depends on builtin math spellings, `__builtin_copysign*`, and the unresolved `link_error` oracle. Unlike some neighbors it does not rely on dump scans; it is a direct semantic test expressed as folded conditional checks.

## Integration Points
This is a central positive-folding regression for GCC’s scalar math constant folder. It covers both exact identities and approximate values, plus sign-sensitive corner cases.

## Risks
Approximate checks use coarse windows, which makes the test robust but less precise. The `sincos` validation depends on optimization-time propagation of local variables and is therefore guarded by `__OPTIMIZE__`.

## Test/Build Signals
`dg-do link` means the optimizer is expected to fold the guarded conditions enough that no `link_error` call survives. The source also acts as human-readable executable documentation for expected builtin results.
