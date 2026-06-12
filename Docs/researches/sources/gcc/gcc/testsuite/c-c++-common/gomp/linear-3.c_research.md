# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/linear-3.c

## Purpose
Exercises OpenMP `linear` clause parsing and step-expression rules across SIMD, `for`, and `declare simd` forms. In this file the main surface area is `declare`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- OpenMP directive heads exercised: `declare`.

## Control Flow
- No top-level function body was detected; the file acts as a declaration- or pragma-only parser test.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-fopenmp"; "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `declare`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile
- `dg-options`: "-fopenmp"
- `dg-additional-options`: "-Wno-deprecated-openmp"
- `dg-error` appears 2 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
