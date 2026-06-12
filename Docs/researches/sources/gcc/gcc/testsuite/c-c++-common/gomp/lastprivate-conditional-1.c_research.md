# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/lastprivate-conditional-1.c

## Purpose
Checks where conditional `lastprivate` is accepted or rejected, with emphasis on construct restrictions and scalar-only requirements. In this file the main surface area is `teams`, `distribute`, `parallel`, `master`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Struct declarations: `S`.
- Defined functions: `foo`, `bar`.
- OpenMP directive heads exercised: `teams`, `distribute`, `parallel`, `master`, `taskloop`.

## Control Flow
- `foo`: uses `teams`, `distribute`, `parallel`, `master`, `taskloop`; contains 8 explicit loop(s); contains 8 conditional branch(es); calls `lastprivate`.
- `bar`: uses `parallel`; contains 1 explicit loop(s); contains 1 conditional branch(es); calls `lastprivate`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `teams`, `distribute`, `parallel`, `master`, `taskloop`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- `dg-additional-options`: "-Wno-deprecated-openmp"
- `dg-error` appears 9 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
