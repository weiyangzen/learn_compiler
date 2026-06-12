# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-3.c

## Purpose
This file is a runtime vectorization regression test. It executes one or more loops over fixed test data, validates the produced values with explicit checks or `abort()`, and uses dump directives to assert whether GCC should or should not vectorize the target loops.

## Important APIs/Data Structures
- Included interfaces: `stdarg.h`, `tree-vect.h`.
- Key macros: `#define N 20`.
- Primary globals/types visible in the file: `float a[N]`; `float e[N]`; `float b[N] = {0,3,6,9,12,15,18,21,24,27,30,33,36,39,42,45}`; `float c[N] = {0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15}`; `float d[N] = {0,2,4,6,8,10,12,14,16,18,20,22,24,26,28,30}`; `int ic[N] = {0,3,6,9,12,15,18,21,24,27,30,33,36,39,42,45}`.
- Defined entrypoints: `__attribute__ ((noinline)) int main1()`, `int main(void)`.
- Visible call surface in the source: `abort`, `check_vect`.

## Control Flow
`main` first calls `check_vect()` to skip unsupported targets, then executes `main1` for the actual workload. `main1` runs the candidate vector loop(s) over test arrays and follows them with scalar verification loops or direct predicates that call `abort()` on mismatch. Verification loops marked with `#pragma GCC novector` intentionally stay scalar so they do not interfere with the optimization signal under test.

Observed structural signals: 2 `for` loop(s); 1 conditional branch(es); 2 return site(s); pragma usage: GCC novector.

## Dependencies
- `stdarg.h` for standard-library or helper declarations used directly in the test.
- `tree-vect.h` for the vector test runtime support such as `check_vect()` and common target feature plumbing.
- Effective-target gates: `dg-require-effective-target vect_int`; `dg-require-effective-target vect_float`.
- Compiler-option dependencies: `dg-additional-options "-fdump-tree-optimized-details-blocks"`.

## Integration Points
- Hooks into the shared vector runtime through `check_vect()` before executing the workload on a supported target.
- Contributes a focused regression to `gcc.dg/vect` where DejaGnu matches vectorizer dumps or successful compilation against the expected optimization outcome.
- Its scalar validation path turns optimizer miscompilations into hard runtime failures, complementing dump-based expectations.

## Risks
- The runtime checks are exact and often compare floating-point or lane-wise results directly, so changes in initialization or target math behavior can flip the test from optimization coverage to correctness failure.

## Test/Build Signals
- Front-end/test driver setup: `dg-require-effective-target vect_int`; `dg-require-effective-target vect_float`; `dg-add-options bind_pic_locally`; `dg-additional-options "-fdump-tree-optimized-details-blocks"`.
- Expected pass/fail signals: `dg-final { scan-tree-dump-times "vectorized 1 loops" 1 "vect" }`; `dg-final { scan-tree-dump-times "Vectorizing an unaligned access" 0 "vect" }`; `dg-final { scan-tree-dump-not "Invalid sum" "optimized" }`.
- Runtime signal: any verification mismatch calls `abort()`, turning semantic regressions into execution failures.
