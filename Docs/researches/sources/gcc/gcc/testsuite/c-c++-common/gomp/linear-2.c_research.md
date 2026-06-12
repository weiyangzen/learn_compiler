# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/linear-2.c

## Purpose
Exercises OpenMP `linear` clause parsing and step-expression rules across SIMD, `for`, and `declare simd` forms. In this file the main surface area is `declare`, `simd`, `parallel`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`.
- OpenMP directive heads exercised: `declare`, `simd`, `parallel`.

## Control Flow
- `foo`: uses `simd`, `parallel`; contains 12 explicit loop(s); calls `linear`, `step`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.
- Harness-supplied build flags: "-fopenmp"; "-Wno-deprecated-openmp".

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `declare`, `simd`, `parallel`, along with clause parsing and semantic checks attached to those directives.

## Risks
- Target-specific options or mode switches make this testcase sensitive to configuration drift across architectures and front ends.

## Test/Build Signals
- `dg-do`: compile
- `dg-options`: "-fopenmp"
- `dg-additional-options`: "-Wno-deprecated-openmp"
