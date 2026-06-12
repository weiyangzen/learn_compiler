# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/lastprivate-conditional-2.c

## Purpose
Checks where conditional `lastprivate` is accepted or rejected, with emphasis on construct restrictions and scalar-only requirements. In this file the main surface area is `parallel`, `for`, `simd`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`.
- OpenMP directive heads exercised: `parallel`, `for`, `simd`.

## Control Flow
- `foo`: uses `parallel`, `for`, `simd`; contains 5 explicit loop(s); contains 5 conditional branch(es); calls `lastprivate`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `parallel`, `for`, `simd`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The main maintenance risk is that a compact testcase like this often encodes several language rules at once, so future edits can accidentally narrow its coverage.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
