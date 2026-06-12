# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/order-5.c

## Purpose
Validates `order(...)` clause parsing and semantic restrictions on loops and SIMD constructs. In this file the main surface area is `for`, `simd`, `parallel`, `teams`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`, `f3`, `f4`.
- OpenMP directive heads exercised: `for`, `simd`, `parallel`, `teams`, `distribute`, and 1 more.

## Control Flow
- `f1`: uses `for`, `simd`; contains 3 explicit loop(s); calls `order`.
- `f2`: uses `parallel`, `teams`, `distribute`, `taskloop`; contains 9 explicit loop(s); calls `order`.
- `f3`: uses `for`, `simd`; contains 3 explicit loop(s); calls `order`.
- `f4`: uses `parallel`, `teams`, `distribute`, `taskloop`; contains 9 explicit loop(s); calls `order`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `for`, `simd`, `parallel`, `teams`, `distribute`, and 1 more, along with clause parsing and semantic checks attached to those directives.

## Risks
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
