# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-simd-clone-2.c

## Purpose
Checks OpenMP SIMD clone generation and clone use in vectorized callers, including in-branch and notinbranch variants, simdlen handling, and mixed-type call signatures. The file ensures GCC can materialize or select SIMD clones without breaking scalar semantics. Top intent comments: none. Declared dg-do modes: none.

## Important APIs/data structures
Functions/call targets: aligned, simdlen, uniform, linear, foo, bar, baz, main, check_vect, abort. Preprocessor knobs and constants: N. Attributes shaping optimization behavior: aligned (32, noinline, noinline, noclone. Pragmas steering vectorization or OpenMP SIMD behavior: #pragma omp declare simd simdlen(4) notinbranch aligned(a:16) uniform(a) linear(b), #pragma omp declare simd simdlen(4) notinbranch aligned(a:32) uniform(a) linear(b), #pragma omp declare simd simdlen(2) notinbranch aligned(a:16) uniform(a) linear(b), #pragma omp declare simd simdlen(2) notinbranch aligned(a:32) uniform(a) linear(b), #pragma omp declare simd simdlen(8) notinbranch aligned(a:16) uniform(a) linear(b), #pragma omp declare simd simdlen(8) notinbranch aligned(a:32) uniform(a) linear(b), and 2 more.

## Control flow
The control flow is centered on a compact kernel loop that the vectorizer is expected to analyze, followed by a scalar or `novector` validation pass when the file is runnable. A `#pragma GCC novector` region explicitly preserves the scalar reference path. Visible structured control includes 3 `for` loop(s), 1 `if` branch(es). There are 1 explicit return path(s).

## Dependencies
Direct includes: "tree-vect.h". Required effective targets: vect_simd_clones. Additional compiler or target options: -fopenmp-simd, -mavx. Additional source directives: none. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: none. Skip/xfail conditions: none. Key `dg-final` or dump assertions: none. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
Coverage is target-sensitive because the test only runs or scans on machines that satisfy specific vector feature predicates. OpenMP SIMD clone tests are sensitive to backend-specific clone support, simdlen availability, and epilogue decisions.

## Test/build signals
Primary harness mode: none. Effective-target gates: vect_simd_clones. Extra build flags: -fopenmp-simd, -mavx. The file contains 0 `dg-final` postconditions, 2 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
