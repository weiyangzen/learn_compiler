# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/loop-5.c

## Purpose
Exercises `omp loop` and related loop-associated directives, focusing on nesting, binding, and iteration-variable diagnostics. In this file the main surface area is `parallel`, `target`, `teams`, and the testcase is primarily a compile-time check.

## Important APIs/Data Structures
- Defined functions: `foo`, `bar`, `baz`, `qux`.
- OpenMP directive heads exercised: `parallel`, `target`, `teams`.

## Control Flow
- `foo`: uses `parallel`; contains 1 explicit loop(s); calls `default`, `reduction`, `shared`, `lastprivate`.
- `bar`: uses `target`; contains 1 explicit loop(s); calls `default`, `reduction`, `shared`, `lastprivate`.
- `baz`: uses `teams`; contains 1 explicit loop(s); calls `default`, `reduction`, `shared`, `lastprivate`.
- `qux`: uses `target`; contains 1 explicit loop(s); calls `default`, `reduction`, `shared`, `lastprivate`.

## Dependencies
- No project headers are included; the testcase is largely self-contained and relies on the compiler-built OpenMP surface.

## Integration Points
- Integrated through the GCC `c-c++-common/gomp` testsuite, so it is intended to be shared between the C and C++ OpenMP front ends unless gated otherwise.
- Primary compiler touchpoints are the handlers for `parallel`, `target`, `teams`, along with clause parsing and semantic checks attached to those directives.

## Risks
- The semantics under test depend on OpenMP region classification, so small parser or gimplifier changes can affect multiple diagnostics at once.

## Test/Build Signals
- No explicit `dg-*` harness directives were parsed from comments; this relies on default testsuite behavior.
