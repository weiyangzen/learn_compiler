# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/masked-2.c

## Purpose
Exercises the OpenMP `masked` construct, including `filter` expressions and combined forms such as `masked taskloop simd`. In this file the main surface area is `masked`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Struct declarations: `S`.
- Defined functions: `foo`.
- OpenMP directive heads exercised: `masked`.

## Control Flow
- `foo`: uses `masked`; calls `filter`, `bar`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `masked`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.

## Test/Build Signals
- `dg-error` appears 2 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
