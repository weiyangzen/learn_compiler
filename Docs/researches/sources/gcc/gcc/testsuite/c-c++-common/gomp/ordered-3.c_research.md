# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/ordered-3.c

## Purpose
Validates `order(...)` clause parsing and semantic restrictions on loops and SIMD constructs. In this file the main surface area is `for`, `ordered`, `simd`, `parallel`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`, `bar`, `baz`.
- OpenMP/runtime APIs mentioned: `omp_cur_iteration`.
- OpenMP directive heads exercised: `for`, `ordered`, `simd`, `parallel`.

## Control Flow
- `foo`: uses `for`, `ordered`, `simd`, `parallel`; contains 15 explicit loop(s); calls `ordered`, `depend`, `doacross`.
- `bar`: uses `ordered`.
- `baz`: uses `ordered`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-fopenmp"; "-Wno-deprecated-openmp".
- External/runtime symbols referenced from the file: `omp_cur_iteration`.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `for`, `ordered`, `simd`, `parallel`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile
- `dg-options`: "-fopenmp"
- `dg-additional-options`: "-Wno-deprecated-openmp"
- `dg-error` appears 18 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
