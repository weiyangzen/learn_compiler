# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/loop-3.c

## Purpose
Exercises `omp loop` and related loop-associated directives, focusing on nesting, binding, and iteration-variable diagnostics. In this file the main surface area is `loop`, `parallel`, `critical`, `master`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`, `f3`.
- OpenMP/runtime APIs mentioned: `omp_get_thread_num`.
- OpenMP directive heads exercised: `loop`, `parallel`, `critical`, `master`, `sections`, and 10 more.

## Control Flow
- `f1`: uses `loop`; contains 1 explicit loop(s).
- `f2`: uses `parallel`, `loop`, `critical`, `master`, `sections`, and 10 more; contains 24 explicit loop(s); calls `num_threads`, `omp_get_thread_num`, `private`, `bind`, `lastprivate`.
- `f3`: uses `simd`, `loop`; contains 2 explicit loop(s); calls `bind`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-Wno-deprecated-openmp".
- External/runtime symbols referenced from the file: `omp_get_thread_num`.
- The source has language-mode conditionals, so C and C++ front ends do not necessarily take the same parse path.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `loop`, `parallel`, `critical`, `master`, `sections`, and 10 more, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- `dg-additional-options`: "-Wno-deprecated-openmp"
- `dg-error` appears 18 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
