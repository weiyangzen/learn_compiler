# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/loop-2.c

## Purpose
Exercises `omp loop` and related loop-associated directives, focusing on nesting, binding, and iteration-variable diagnostics. In this file the main surface area is `loop`, `teams`, `parallel`, `taskgroup`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f0`, `f1`, `f2`, `f3`, `f4`.
- OpenMP/runtime APIs mentioned: `omp_get_thread_num`.
- OpenMP directive heads exercised: `loop`, `teams`, `parallel`, `taskgroup`, `distribute`, and 10 more.

## Control Flow
- `f0`: uses `loop`; contains 1 explicit loop(s); calls `bind`, `order`.
- `f1`: uses `teams`, `loop`; contains 4 explicit loop(s); calls `bind`, `lastprivate`.
- `f2`: uses `loop`, `parallel`, `taskgroup`, `teams`, `distribute`, and 1 more; contains 8 explicit loop(s); calls `bind`, `order`, `private`, `lastprivate`.
- `f3`: uses `loop`, `parallel`, `critical`, `master`, `sections`, and 10 more; contains 40 explicit loop(s); calls `order`, `bind`, `num_threads`, `omp_get_thread_num`, `private`, and 1 more.
- `f4`: uses `ordered`, `loop`; contains 2 explicit loop(s); calls `private`, `bind`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-Wno-deprecated-openmp".
- External/runtime symbols referenced from the file: `omp_get_thread_num`.
- The source has language-mode conditionals, so C and C++ front ends do not necessarily take the same parse path.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `loop`, `teams`, `parallel`, `taskgroup`, `distribute`, and 10 more, along with clause parsing and semantic checks attached to those directives.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- `dg-additional-options`: "-Wno-deprecated-openmp"
