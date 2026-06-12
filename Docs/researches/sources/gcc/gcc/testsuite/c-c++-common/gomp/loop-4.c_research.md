# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/loop-4.c

## Purpose
Exercises `omp loop` and related loop-associated directives, focusing on nesting, binding, and iteration-variable diagnostics. In this file the main surface area is `master`, `loop`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`.
- OpenMP directive heads exercised: `master`, `loop`.

## Control Flow
- `f1`: uses `master`, `loop`; contains 7 explicit loop(s); calls `bind`.
- `f2`: uses `loop`; contains 3 explicit loop(s); calls `bind`, `reduction`, `lastprivate`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `master`, `loop`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-additional-options`: "-Wno-deprecated-openmp"
- `dg-error` appears 10 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
