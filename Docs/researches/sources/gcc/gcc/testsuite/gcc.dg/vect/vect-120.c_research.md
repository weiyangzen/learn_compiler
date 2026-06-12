# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-120.c

## Purpose
This file is a compile-only vectorization regression test. It defines one or more loop kernels over local or global arrays and uses `dg-final` dump scans to check the vectorizer’s decision and the shape of the optimized IR.

## Important APIs/Data Structures
- Primary globals/types visible in the file: `int i`; `float z = a[i]`; `int n = b[i]`.
- Defined entrypoints: `static inline float i2f(int x)`, `static inline float vect_ldexpf(float x, int n)`, `void tV()`.
- Visible call surface in the source: `aligned`.

## Control Flow
The file centers on one or more loop kernels whose bodies exercise a specific dependence, access pattern, or operation mix. Control flow is intentionally simple so the vectorizer decision is driven by the targeted loop structure rather than unrelated program logic.

Observed structural signals: 1 `for` loop(s); 2 return site(s).

## Dependencies
- Effective-target gates: `dg-require-effective-target vect_float`; `dg-require-effective-target vect_shift`; `dg-require-effective-target vect_floatint_cvt`.
- Compiler-option dependencies: `dg-additional-options "-fdump-tree-optimized-details-blocks"`.

## Integration Points
- Contributes a focused regression to `gcc.dg/vect` where DejaGnu matches vectorizer dumps or successful compilation against the expected optimization outcome.

## Risks
- The file is small and purpose-built, so its main risk is that innocuous source cleanup can alter the exact loop shape or dump text the testsuite expects.

## Test/Build Signals
- Front-end/test driver setup: `dg-do compile`; `dg-require-effective-target vect_float`; `dg-require-effective-target vect_shift`; `dg-require-effective-target vect_floatint_cvt`; `dg-additional-options "-fdump-tree-optimized-details-blocks"`.
- Expected pass/fail signals: `dg-final { scan-tree-dump-times "vectorized 1 loops" 1 "vect" }`; `dg-final { scan-tree-dump-not "Invalid sum" "optimized" }`.
