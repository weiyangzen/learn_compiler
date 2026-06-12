# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/lastprivate-conditional-3.c

## Purpose
Checks where conditional `lastprivate` is accepted or rejected, with emphasis on construct restrictions and scalar-only requirements. In this file the main surface area is `parallel`, `for`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`.
- OpenMP directive heads exercised: `parallel`, `for`.

## Control Flow
- `foo`: uses `parallel`, `for`; contains 20 explicit loop(s); calls `lastprivate`, `collapse`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `parallel`, `for`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.

## Test/Build Signals
- `dg-warning` appears 8 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
