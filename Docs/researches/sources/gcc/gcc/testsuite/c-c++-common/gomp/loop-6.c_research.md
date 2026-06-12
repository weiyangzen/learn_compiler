# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/loop-6.c

## Purpose
Exercises `omp loop` and related loop-associated directives, focusing on nesting, binding, and iteration-variable diagnostics. In this file the main surface area is `for`, `ordered`, `distribute`, `taskloop`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`, `f3`.
- OpenMP directive heads exercised: `for`, `ordered`, `distribute`, `taskloop`.

## Control Flow
- `f1`: uses `for`, `ordered`; contains 38 explicit loop(s); calls `collapse`, `schedule`, `ordered`, `depend`.
- `f2`: uses `distribute`; contains 10 explicit loop(s); calls `dist_schedule`, `collapse`, `schedule`.
- `f3`: uses `taskloop`; contains 4 explicit loop(s); calls `collapse`, `grainsize`, `num_tasks`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `for`, `ordered`, `distribute`, `taskloop`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-additional-options`: "-Wno-deprecated-openmp"
- `dg-error` appears 23 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
