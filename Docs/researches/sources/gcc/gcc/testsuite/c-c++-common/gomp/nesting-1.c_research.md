# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/nesting-1.c

## Purpose
Exercises legal nesting combinations among `parallel`, `target`, `target data`, and related regions. In this file the main surface area is `parallel`, `target`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `f_omp_parallel`, `f_omp_target`, `f_omp_target_data`.
- OpenMP directive heads exercised: `parallel`, `target`.

## Control Flow
- `f_omp_parallel`: uses `parallel`, `target`; calls `map`, `to`.
- `f_omp_target`: uses `target`, `parallel`.
- `f_omp_target_data`: uses `target`, `parallel`; calls `map`, `to`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `parallel`, `target`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
