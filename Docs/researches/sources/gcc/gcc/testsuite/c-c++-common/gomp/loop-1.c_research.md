# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/loop-1.c

## Purpose
Exercises `omp loop` and related loop-associated directives, focusing on nesting, binding, and iteration-variable diagnostics. In this file the main surface area is `simd`, `loop`, `for`, `parallel`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, and 1 more.
- OpenMP/runtime APIs mentioned: `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, `omp_get_cancellation`.
- OpenMP directive heads exercised: `simd`, `loop`, `for`, `parallel`, `critical`, and 5 more.

## Control Flow
- `f1`: uses `simd`, `loop`; contains 2 explicit loop(s); calls `order`.
- `f2`: uses `for`, `loop`; contains 2 explicit loop(s); calls `order`.
- `f3`: uses `for`, `loop`; contains 2 explicit loop(s); calls `order`.
- `f4`: uses `loop`, `parallel`, `simd`, `critical`, `ordered`, and 1 more; contains 14 explicit loop(s); calls `order`, `bind`, `foo`, `omp_get_thread_num`, `omp_get_num_threads`, and 2 more.
- `f5`: uses `parallel`, `loop`, `simd`, `critical`, `ordered`, and 4 more; contains 17 explicit loop(s); calls `foo`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, `omp_get_cancellation`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-Wno-deprecated-openmp".
- External/runtime symbols referenced from the file: `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, `omp_get_cancellation`.
- The source has language-mode conditionals, so C and C++ front ends do not necessarily take the same parse path.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `simd`, `loop`, `for`, `parallel`, `critical`, and 5 more, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-additional-options`: "-Wno-deprecated-openmp"
- `dg-error` appears 36 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
