# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/map-incomplete-type.c

## Purpose
Validates target `map` clause typing, array-section bounds, contiguity, and mappability diagnostics. In this file the main surface area is `target`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Struct declarations: `incomplete_t`.
- Defined functions: `foo`.
- OpenMP directive heads exercised: `target`.

## Control Flow
- `foo`: uses `target`; calls `map`.
- Expected failures are encoded inline with `dg-error`/`dg-warning`, so the effective control flow is dominated by parser and semantic validation rather than useful runtime work.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `target`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Diagnostic wording and token-location changes can break the test even when compiler behavior remains semantically correct.
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- `dg-error` appears 3 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
- `dg-note` appears 1 time(s), so pass/fail depends on diagnostic matching rather than runtime state.
