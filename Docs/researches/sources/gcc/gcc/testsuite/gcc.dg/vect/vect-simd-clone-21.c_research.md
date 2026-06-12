# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-simd-clone-21.c

## Purpose
Checks OpenMP SIMD clone generation and clone use in vectorized callers, including in-branch and notinbranch variants, simdlen handling, and mixed-type call signatures. The file ensures GCC can materialize or select SIMD clones without breaking scalar semantics. Top intent comments: none. Declared dg-do modes: compile.

## Important APIs/data structures
Functions/call targets: simdlen, foo. Attributes shaping optimization behavior: noinline. Pragmas steering vectorization or OpenMP SIMD behavior: #pragma omp declare simd simdlen(4) inbranch.

## Control flow
The control flow is compile-test-oriented: one or more kernel loops are emitted specifically so tree-vect dump scanning can confirm recognition or rejection. There are 1 explicit return path(s).

## Dependencies
Direct includes: none. Required effective targets: vect_simd_clones. Additional compiler or target options: -fopenmp-simd. Additional source directives: none. Most tests depend on GCC's DejaGnu harness plus `tree-vect.h` helpers such as `check_vect()` and the configured scan-tree dump machinery rather than on project-local runtime libraries.

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives that select compile/run mode, gate on vector capabilities, and inspect vectorizer dumps. Declared run modes: compile. Skip/xfail conditions: none. Key `dg-final` or dump assertions: vectorized 1 loops, vect, MASK_STORE. When the file includes another local test fragment, that include is part of the test composition rather than a reusable library boundary.

## Risks
Coverage is target-sensitive because the test only runs or scans on machines that satisfy specific vector feature predicates. Dump-string coupling is brittle: pass renaming, pattern wording changes, or different vectorization strategies can break the test without a user-visible miscompile. OpenMP SIMD clone tests are sensitive to backend-specific clone support, simdlen availability, and epilogue decisions.

## Test/build signals
Primary harness mode: compile. Effective-target gates: vect_simd_clones. Extra build flags: -fopenmp-simd. The file contains 2 `dg-final` postconditions, 0 expected warning directives, and 0 expected error directives. Successful execution is signaled either by clean completion of `main`/`main1` with no `abort` or `__builtin_abort`, or by matching the requested tree-vect dump patterns in compile-only cases.
