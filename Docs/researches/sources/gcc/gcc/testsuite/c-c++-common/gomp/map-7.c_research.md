# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/map-7.c

## Purpose
Validates target `map` clause typing, array-section bounds, contiguity, and mappability diagnostics. In this file the main surface area is `target`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Preprocessor helpers: `N`.
- Defined functions: `foo`.
- OpenMP directive heads exercised: `target`.

## Control Flow
- `foo`: uses `target`; calls `map`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `target`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- `dg-do`: compile
