# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/order-6.c

## Purpose
Validates `order(...)` clause parsing and semantic restrictions on loops and SIMD constructs. In this file the main surface area is `simd`, `parallel`, `critical`, `ordered`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, and 1 more.
- OpenMP/runtime APIs mentioned: `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, `omp_get_cancellation`.
- OpenMP directive heads exercised: `simd`, `parallel`, `critical`, `ordered`, `atomic`, and 3 more.

## Control Flow
- `f1`: uses `simd`, `parallel`, `critical`, `ordered`, `atomic`; contains 12 explicit loop(s); calls `order`, `foo`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, and 1 more.
- `f2`: uses `for`, `parallel`, `simd`, `critical`, `ordered`, and 1 more; contains 12 explicit loop(s); calls `order`, `foo`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, and 1 more.
- `f3`: uses `for`, `parallel`, `simd`, `critical`, `ordered`, and 3 more; contains 15 explicit loop(s); calls `order`, `foo`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, and 1 more.
- `f4`: uses `simd`, `parallel`, `critical`, `ordered`, `atomic`; contains 12 explicit loop(s); calls `order`, `foo`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, and 1 more.
- `f5`: uses `for`, `parallel`, `simd`, `critical`, `ordered`, and 1 more; contains 12 explicit loop(s); calls `order`, `foo`, `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, and 1 more.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- External/runtime symbols referenced from the file: `omp_get_thread_num`, `omp_get_num_threads`, `omp_target_is_present`, `omp_get_cancellation`.
- The source has language-mode conditionals, so C and C++ front ends do not necessarily take the same parse path.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `simd`, `parallel`, `critical`, `ordered`, `atomic`, and 3 more, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.

## Test/Build Signals
- `dg-error` appears 74 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
