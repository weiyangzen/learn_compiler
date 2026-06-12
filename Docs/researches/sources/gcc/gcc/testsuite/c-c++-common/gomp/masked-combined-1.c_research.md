# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/masked-combined-1.c

## Purpose
Checks combined `masked` forms and how clause combinations are parsed on loop-associated constructs. In this file the main surface area is `parallel`, `masked`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`.
- OpenMP directive heads exercised: `parallel`, `masked`.

## Control Flow
- `foo`: uses `parallel`, `masked`; contains 9 explicit loop(s); calls `default`, `private`, `filter`, `firstprivate`, `bar`, and 3 more.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `parallel`, `masked`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The main maintenance risk is that a compact testcase like this often encodes several language rules at once, so future edits can accidentally narrow its coverage.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
