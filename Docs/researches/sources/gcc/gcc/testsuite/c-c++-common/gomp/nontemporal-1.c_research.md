# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/nontemporal-1.c

## Purpose
Checks acceptance and optimization-oriented handling of the `nontemporal` clause on SIMD loops. In this file the main surface area is `simd`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Preprocessor helpers: `N`.
- Defined functions: `foo`.
- OpenMP directive heads exercised: `simd`.

## Control Flow
- `foo`: uses `simd`; contains 2 explicit loop(s); calls `nontemporal`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-O2".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `simd`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile
- `dg-additional-options`: "-O2"
