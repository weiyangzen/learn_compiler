# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/masked-combined-2.c

## Purpose
Checks combined `masked` forms and how clause combinations are parsed on loop-associated constructs. In this file the main surface area is `taskgroup`, `parallel`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`.
- OpenMP directive heads exercised: `taskgroup`, `parallel`.

## Control Flow
- `foo`: uses `taskgroup`, `parallel`; contains 2 explicit loop(s); calls `task_reduction`, `in_reduction`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `taskgroup`, `parallel`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.

## Test/Build Signals
- `dg-error` appears 2 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
