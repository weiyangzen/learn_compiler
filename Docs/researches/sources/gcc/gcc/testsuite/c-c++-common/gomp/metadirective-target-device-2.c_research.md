# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/metadirective-target-device-2.c

## Purpose
Validates OpenMP `metadirective` selector parsing, variant selection, and lowering expectations. In this file the main surface area is `metadirective`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, and 3 more.
- OpenMP/runtime APIs mentioned: `omp_get_initial_device`, `omp_get_default_device`, `omp_get_num_devices`, `omp_get_device_num`.
- OpenMP directive heads exercised: `metadirective`.

## Control Flow
- `f1`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `device_num`, `kind`, `default`, `at`, and 1 more.
- `f2`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `device_num`, `kind`, `default`, `at`, and 1 more.
- `f3`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `device_num`, `kind`, `at`, `message`, and 1 more.
- `f4`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `device_num`, `kind`, `at`, `message`, and 1 more.
- `f5`: uses `metadirective`; contains 1 explicit loop(s); calls `when`, `device_num`, `omp_get_default_device`, `kind`, `default`, and 2 more.
- After the front end accepts the source, the testsuite also inspects optimized dumps, so success depends on both parsing and later compiler pipeline behavior.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-fdump-tree-optimized"; "-Wno-deprecated-openmp".
- External/runtime symbols referenced from the file: `omp_get_initial_device`, `omp_get_default_device`, `omp_get_num_devices`, `omp_get_device_num`.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `metadirective`, along with clause parsing and semantic checks attached to those directives.
- `dg-final` expectations tie the file into middle-end or dump-verification stages, not just parser acceptance.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- Dump-based checks are brittle against optimization pass refactoring because symbol names and fold shapes may change without user-visible regressions.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-fdump-tree-optimized"; "-Wno-deprecated-openmp"
- `dg-final`: 12 post-pass scan/check directive(s), typically for optimized dump validation.
