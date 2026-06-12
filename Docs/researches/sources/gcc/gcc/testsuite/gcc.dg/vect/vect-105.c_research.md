# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-105.c

## Purpose
This file is a runtime vectorization regression test. It executes one or more loops over fixed test data, validates the produced values with explicit checks or `abort()`, and uses dump directives to assert whether GCC should or should not vectorize the target loops.

## Important APIs/Data Structures
- Included interfaces: `stdlib.h`, `stdarg.h`, `tree-vect.h`.
- Key macros: `#define N 4`.
- Primary globals/types visible in the file: `int a[N][N]`; `int b[N][N]`; `static int a[N][N] = {{1,2,3,11},{4,5,6,12},{7,8,9,13},{34,45,67,83}}`; `static int b[N][N] = {{17,28,15,23},{0,2,3,24},{4,31,82,25},{29,31,432,256}}`; `static int c[N][N] = {{1,2,3,11},{4,9,13,34},{45,67,83,13},{34,45,67,83}}`; `struct extraction *p`.
- Defined entrypoints: `__attribute__ ((noinline)) int main1(int x)`, `int main(void)`.
- Visible call surface in the source: `malloc`, `volatile`, `abort`, `check_vect`.

## Control Flow
`main` first calls `check_vect()` to skip unsupported targets, then executes `main1` for the actual workload. `main1` runs the candidate vector loop(s) over test arrays and follows them with scalar verification loops or direct predicates that call `abort()` on mismatch. Verification loops marked with `#pragma GCC novector` intentionally stay scalar so they do not interfere with the optimization signal under test.

Observed structural signals: 6 `for` loop(s); 1 conditional branch(es); 2 return site(s); pragma usage: GCC unroll 0; GCC novector.

## Dependencies
- `stdlib.h` for standard-library or helper declarations used directly in the test.
- `stdarg.h` for standard-library or helper declarations used directly in the test.
- `tree-vect.h` for the vector test runtime support such as `check_vect()` and common target feature plumbing.
- Effective-target gates: `dg-require-effective-target vect_int`.
- Compiler-option dependencies: `dg-additional-options "-fdump-tree-optimized-details-blocks"`.

## Integration Points
- Hooks into the shared vector runtime through `check_vect()` before executing the workload on a supported target.
- Contributes a focused regression to `gcc.dg/vect` where DejaGnu matches vectorizer dumps or successful compilation against the expected optimization outcome.
- Its scalar validation path turns optimizer miscompilations into hard runtime failures, complementing dump-based expectations.

## Risks
- The runtime checks are exact and often compare floating-point or lane-wise results directly, so changes in initialization or target math behavior can flip the test from optimization coverage to correctness failure.

## Test/Build Signals
- Front-end/test driver setup: `dg-require-effective-target vect_int`; `dg-additional-options "-fdump-tree-optimized-details-blocks"`.
- Expected pass/fail signals: `dg-final { scan-tree-dump-times "vectorized 1 loops" 1 "vect" }`; `dg-final { scan-tree-dump-times "Alignment of access forced using versioning" 2 "vect" { target { vect_no_align && { ! vect_hw_misalign } } } }`; `dg-final { scan-tree-dump-times "possible dependence between data-refs" 0 "vect" }`; `dg-final { scan-tree-dump-not "Invalid sum" "optimized" }`.
- Runtime signal: any verification mismatch calls `abort()`, turning semantic regressions into execution failures.
