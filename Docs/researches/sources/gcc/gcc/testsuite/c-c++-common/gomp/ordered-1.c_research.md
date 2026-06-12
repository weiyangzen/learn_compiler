# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/ordered-1.c

## Purpose
Validates `order(...)` clause parsing and semantic restrictions on loops and SIMD constructs. In this file the main surface area is `ordered`, `simd`, and the testcase is primarily a runtime/execution check.

## Important APIs/Data Structures
- Preprocessor helpers: `N`.
- Defined functions: `bar`, `foo`, `main`.
- OpenMP directive heads exercised: `ordered`, `simd`.

## Control Flow
- `bar`: contains 3 explicit loop(s); contains 7 conditional branch(es); calls `abort`.
- `foo`: uses `ordered`; calls `bar`.
- `main`: uses `simd`, `ordered`; contains 7 explicit loop(s); contains 2 conditional branch(es); calls `safelen`, `foo`, `bar`, `abort`.
- Runtime validation is performed with `abort()`, which turns semantic mismatches into test failures immediately.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-O2 -fopenmp-simd"; "-msse2" { target sse2_runtime; "-mavx" { target avx_runtime.
- The source has language-mode conditionals, so C and C++ front ends do not necessarily take the same parse path.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `ordered`, `simd`, along with clause parsing and semantic checks attached to those directives.
- Files with `main`/`abort` also integrate with the runtime library or simulator path used by Dejagnu execution tests.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- Runtime tests can become flaky if vectorization, offloading, or scheduling assumptions change underneath the ordered/parallel semantics being asserted.

## Test/Build Signals
- `dg-do`: run
- `dg-options`: "-O2 -fopenmp-simd"
- `dg-additional-options`: "-msse2" { target sse2_runtime; "-mavx" { target avx_runtime
