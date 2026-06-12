# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/metadirective-1.c

## Purpose
Validates OpenMP `metadirective` selector parsing, variant selection, and lowering expectations. In this file the main surface area is `metadirective`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Preprocessor helpers: `N`.
- Defined functions: `f`.
- OpenMP directive heads exercised: `metadirective`.

## Control Flow
- `f`: uses `metadirective`; contains 9 explicit loop(s); calls `default`, `otherwise`, `where`, `arch`, `when`, and 1 more.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `metadirective`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-Wno-deprecated-openmp"
- `dg-error` appears 10 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
