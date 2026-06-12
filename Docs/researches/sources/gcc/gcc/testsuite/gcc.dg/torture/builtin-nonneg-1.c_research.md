# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-nonneg-1.c

## Purpose
Verifies that GCC can infer nonnegative results for a broad set of builtins, either unconditionally or under simple assumptions about one or both arguments.

## Important APIs/Data Structures
The file is macro-driven. `TEST1`, `TEST2`, `CTEST1`, `ITEST1`, `ARG1TEST1`, `ARG1TEST2`, `ARG2TESTor`, `ARG2TESTand`, and related forms check builtins in families: always nonnegative, nonnegative if one argument is nonnegative, nonnegative if either/both arguments are nonnegative, or integer-returning signbit-style cases.

## Control Flow
`test(double d1, double d2, float f1, float f2, long double ld1, long double ld2)` expands all macros, comparing `signbit(FN(...))` against expectations. `main` exists only to ensure the function is part of the TU; the link step is again the oracle because any surviving failing branch references unresolved functions.

## Dependencies
The file depends on `-ffast-math`, `signbit` family declarations, GCC integer builtins like `parity` and `popcount`, and unresolved failure sinks. It also explicitly excludes `modf*` from one macro family because those calls are not pure/const enough under the chosen options.

## Integration Points
This test targets the optimizer’s range analysis and builtin knowledge tables. It checks whether GCC can exploit semantic nonnegativity to simplify signbit-based reasoning.

## Risks
The semantics are heavily option-dependent because `-ffast-math` and the SSA query-depth parameter affect the amount of reasoning GCC is allowed to do. The test does not validate the numeric builtins directly, only the derived nonnegativity facts.

## Test/Build Signals
`dg-do link` with `-ffast-math --param max-ssa-name-query-depth=3` shows this is an optimization/range-analysis regression. Success means the compiler proves the relevant `signbit` conditions impossible and removes the failure references.
