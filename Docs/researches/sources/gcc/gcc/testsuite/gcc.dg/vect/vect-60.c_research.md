# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-60.c

## Purpose
This file is a runtime vectorization regression test. It executes one or more loops over fixed test data, validates the produced values with explicit checks or `abort()`, and uses dump directives to assert whether GCC should or should not vectorize the target loops.

## Important APIs/Data Structures
- Included interfaces: `stdarg.h`, `tree-vect.h`.
- Key macros: `#define N 256`.
- Primary globals/types visible in the file: `int i`; `float *pa = a`; `float *pb = b`; `float *pc = c`; `int n=N`.
- Defined entrypoints: `__attribute__ ((noinline)) void bar(float *pa, float *pb, float *pc)`, `__attribute__ ((noinline)) int main1(int n)`, `int main(void)`.
- Visible call surface in the source: `__aligned__`, `abort`, `check_vect`.

## Control Flow
`main` first calls `check_vect()` to skip unsupported targets, then executes `main1` for the actual workload. `main1` runs the candidate vector loop(s) over test arrays and follows them with scalar verification loops or direct predicates that call `abort()` on mismatch. Verification loops marked with `#pragma GCC novector` intentionally stay scalar so they do not interfere with the optimization signal under test.

Observed structural signals: 3 `for` loop(s); 2 conditional branch(es); 3 return site(s); pragma usage: GCC novector; GCC novector.

## Dependencies
- `stdarg.h` for standard-library or helper declarations used directly in the test.
- `tree-vect.h` for the vector test runtime support such as `check_vect()` and common target feature plumbing.
- Effective-target gates: `dg-require-effective-target vect_float`.
- Compiler-option dependencies: `dg-additional-options "--param vect-epilogues-nomask=0 -fdump-tree-optimized-details-blocks"`.

## Integration Points
- Hooks into the shared vector runtime through `check_vect()` before executing the workload on a supported target.
- Contributes a focused regression to `gcc.dg/vect` where DejaGnu matches vectorizer dumps or successful compilation against the expected optimization outcome.
- Its scalar validation path turns optimizer miscompilations into hard runtime failures, complementing dump-based expectations.

## Risks
- The expected result already carries an `xfail` condition, so target-specific vectorizer differences are known and may hide regressions or newly fixed behavior.
- The runtime checks are exact and often compare floating-point or lane-wise results directly, so changes in initialization or target math behavior can flip the test from optimization coverage to correctness failure.
- The loop body intentionally uses non-trivial dependence or addressing patterns, making it sensitive to alias analysis, alignment reasoning, and target-specific vector support.

## Test/Build Signals
- Front-end/test driver setup: `dg-additional-options "--param vect-epilogues-nomask=0 -fdump-tree-optimized-details-blocks"`; `dg-require-effective-target vect_float`.
- Expected pass/fail signals: `dg-final { scan-tree-dump-times "vectorized 1 loops" 1 "vect" { xfail { vect_no_align && { ! vect_hw_misalign } } } }`; `dg-final { scan-tree-dump-times "Vectorizing an unaligned access" 2 "vect" { target { ! vect_element_align } xfail { ! vect_unaligned_possible } } }`; `dg-final { scan-tree-dump-times "Vectorizing an unaligned access" 1 "vect" { target { vect_element_align } xfail { ! vect_unaligned_possible } } }`; `dg-final { scan-tree-dump-times "Alignment of access forced using peeling" 0 "vect" { target { { ! vect_element_align } || vect_element_align_preferred } } }`; `dg-final { scan-tree-dump-times "Alignment of access forced using peeling" 1 "vect" { target { vect_element_align && { ! vect_element_align_preferred } } } }`; `dg-final { scan-tree-dump-not "Invalid sum" "optimized" }`.
- Runtime signal: any verification mismatch calls `abort()`, turning semantic regressions into execution failures.
