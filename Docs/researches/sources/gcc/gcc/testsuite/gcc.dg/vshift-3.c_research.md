# Research: sources/gcc/gcc/testsuite/gcc.dg/vshift-3.c

## Purpose
This runtime test is the scalar-shift-count counterpart to `vshift-1.c`. It validates loops where all array elements are shifted by shared scalar counts `b` and `e`.

## Important APIs/data structures
- Defaults `TYPE1` to `int` and `TYPE2` to `long long`.
- Global scalar shift counts are `signed TYPE1 b` and `signed TYPE2 e`.
- Macro `S(x)` defaults to identity but is designed for override by derivative tests.
- Functions `f1` through `f9` mirror the shift kernels from `vshift-1.c`, using `S(b)` or `S(e)`.

## Control flow
- `main()` sets `b = 7` and `e = 12`, seeds data arrays, and runs the shift kernels.
- It checks results against direct C expressions using the same `S(...)` macro.
- Any mismatch aborts the test.

## Dependencies
- Depends on `stdlib.h`, `rand()`, `abort()`, and the macro-override mechanism for `S`.

## Integration points
- Covers optimizer handling of invariant shift counts, which can trigger different vectorization and combine paths than per-element counts.
- Serves as the base for `vshift-4.c`.

## Risks
- As with the other shift tests, correctness assumes shift counts stay in range.
- Inclusion-style reuse in derivative tests means macro interactions matter.

## Test/build signals
- `dg-do run`.
- `dg-options "-O3"`.
- Runtime pass if all invariant-shift kernels match direct references.
