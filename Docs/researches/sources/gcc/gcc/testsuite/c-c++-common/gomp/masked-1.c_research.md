# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/masked-1.c

## Purpose
Exercises the OpenMP `masked` construct, including `filter` expressions and combined forms such as `masked taskloop simd`. In this file the main surface area is `masked`, `parallel`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`.
- OpenMP directive heads exercised: `masked`, `parallel`.

## Control Flow
- `foo`: uses `masked`, `parallel`; contains 1 explicit loop(s); calls `bar`, `filter`, `grainsize`, `simdlen`, `firstprivate`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `masked`, `parallel`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The main maintenance risk is that a compact testcase like this often encodes several language rules at once, so future edits can accidentally narrow its coverage.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
