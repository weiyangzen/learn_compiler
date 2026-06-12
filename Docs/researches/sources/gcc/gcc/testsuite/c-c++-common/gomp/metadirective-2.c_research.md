# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/metadirective-2.c

## Purpose
Validates OpenMP `metadirective` selector parsing, variant selection, and lowering expectations. In this file the main surface area is `metadirective`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Preprocessor helpers: `N`.
- Defined functions: `main`.
- OpenMP directive heads exercised: `metadirective`.

## Control Flow
- `main`: uses `metadirective`; contains 2 explicit loop(s); contains 2 conditional branch(es); calls `default`, `when`, `arch`, `num_teams`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `metadirective`, along with clause parsing and semantic checks attached to those directives.
- Files with `main`/`abort` also integrate with the runtime library or simulator path used by Dejagnu execution tests.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-Wno-deprecated-openmp"
