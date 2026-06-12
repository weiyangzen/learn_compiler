# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/metadirective-no-score.c

## Purpose
Validates OpenMP `metadirective` selector parsing, variant selection, and lowering expectations. In this file the main surface area is `metadirective`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Preprocessor helpers: `omp_initial_device`.
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, and 2 more.
- OpenMP/runtime APIs mentioned: `omp_initial_device`.
- OpenMP directive heads exercised: `metadirective`.

## Control Flow
- `f1`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `kind`, `score`.
- `f2`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `kind`, `arch`, `score`, `isa`.
- `f3`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `kind`, `arch`, `score`, `isa`.
- `f4`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `device_num`, `score`, `kind`.
- `f5`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `device_num`, `kind`, `score`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-foffload=disable".
- External/runtime symbols referenced from the file: `omp_initial_device`.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `metadirective`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile { target x86_64-*-*
- `dg-additional-options`: "-foffload=disable"
- `dg-error` appears 9 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
