# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-attr-1.c

## Purpose
Validates that GCC marks a large catalog of builtin math, complex-math, and integer helper functions as `const` or otherwise optimizable, so duplicate calls with identical arguments can be folded away.

## Important APIs/Data Structures
The file is almost entirely macro-generated test functions. `BUILTIN_TEST*`, `FPTEST*`, `CPTEST*`, and related families emit small wrappers that compare `FN(args)` with itself and call an unresolved `link_failure_*` function on mismatch. The builtin catalog spans scalar math, complex math, bit counting, absolute value, and miscellaneous integer builtins.

## Control Flow
There is no runtime harness beyond `main` returning zero. Instead, the macros instantiate dozens of standalone test functions. The link step is the oracle: if GCC proves duplicate calls equal and removes the conditional branch, no `link_failure_*` reference survives.

## Dependencies
The test depends on `-ffast-math`, unresolved external failure symbols, C library prototypes for many math entry points, and GCC builtin spellings. It also depends on target support for special cases such as infinity-related builtins.

## Integration Points
This is a broad optimizer regression for builtin attribute tables and call-folding rules. It touches front-end builtin registration, middle-end purity/const reasoning, and the testsuite’s link-failure pattern.

## Risks
Because coverage is breadth-first, failures can be noisy: a single attribute regression may break many generated functions. The file checks eliminability of duplicated calls, not the numeric correctness of the builtins themselves.

## Test/Build Signals
`dg-do link` and `-ffast-math` make this an optimization-sensitive link-only test. Success means all generated `link_failure_*` references disappear before link time.
