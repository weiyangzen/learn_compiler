# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/lastprivate-conditional-4.c

## Purpose
Checks where conditional `lastprivate` is accepted or rejected, with emphasis on construct restrictions and scalar-only requirements. In this file the main surface area is `teams`, `parallel`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`.
- OpenMP directive heads exercised: `teams`, `parallel`.

## Control Flow
- `foo`: uses `teams`, `parallel`; contains 1 explicit loop(s); contains 1 conditional branch(es); calls `num_teams`, `firstprivate`, `shared`, `lastprivate`, `bar`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `teams`, `parallel`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
