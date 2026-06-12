# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/ordered-4.c

## Purpose
Validates `order(...)` clause parsing and semantic restrictions on loops and SIMD constructs. In this file the main surface area is `critical`, `simd`, `ordered`, `task`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`, `f3`.
- OpenMP directive heads exercised: `critical`, `simd`, `ordered`, `task`, `taskloop`.

## Control Flow
- `f1`: uses `critical`, `simd`, `ordered`, `task`, `taskloop`; contains 5 explicit loop(s).
- `f2`: uses `ordered`.
- `f3`: uses `ordered`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `critical`, `simd`, `ordered`, `task`, `taskloop`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The main maintenance risk is that a compact testcase like this often encodes several language rules at once, so future edits can accidentally narrow its coverage.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
