# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/loop-10.c

## Purpose
Exercises `omp loop` and related loop-associated directives, focusing on nesting, binding, and iteration-variable diagnostics. In this file the main surface area is `threadprivate`, `for`, `parallel`, `simd`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`, `bar`.
- OpenMP directive heads exercised: `threadprivate`, `for`, `parallel`, `simd`, `taskloop`, and 2 more.

## Control Flow
- `foo`: uses `for`, `parallel`, `simd`, `taskloop`, `loop`; contains 6 explicit loop(s); calls `collapse`, `bind`.
- `bar`: uses `distribute`; contains 3 explicit loop(s); calls `collapse`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `threadprivate`, `for`, `parallel`, `simd`, `taskloop`, and 2 more, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- `dg-error` appears 12 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
