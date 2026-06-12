# Research: sources/gcc/gcc/testsuite/gcc.dg/localalias.c

## Purpose
This testcase runs compiled code from `localalias.c` to validate the generated behavior at execution time. The small body isolates one compiler transformation, diagnostic path, or backend behavior with minimal noise.

## Important APIs/Data Structures
- top-level declaration `extern int test2count;`
- top-level declaration `int testcount;`
- GCC attribute usage `__attribute__((weak,noinline))`

## Control Flow
- Where `abort` appears, runtime execution treats that path as failure, so the valid path is the one that proves the compiler preserved the intended semantics.

## Dependencies
- Harness mode comes from `{ dg-do run } { dg-options "-Wstrict-aliasing=2 -fstrict-aliasing" } { dg-require-alias "" } { dg-additional-sources "localalias-2.c" }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-do run } { dg-options "-Wstrict-aliasing=2 -fstrict-aliasing" } { dg-require-alias "" } { dg-additional-sources "localalias-2.c" }`, which enables the pass, dump stream, or target mode under test.
- External functions `abort`, `tt` must resolve from the runtime or companion translation units.
- External objects `test2count` are supplied outside this file and shape linkage assumptions.

## Integration Points
- This file participates in a sibling testcase cluster: `sources/gcc/gcc/testsuite/gcc.dg/localalias-2.c`.
- `extern` declarations make symbol visibility, aliasing, and cross-unit linkage part of the observed behavior.

## Risks
- Target gating and feature requirements can turn apparent failures into skips, so results depend on the configured DejaGnu environment.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do run } { dg-options "-Wstrict-aliasing=2 -fstrict-aliasing" } { dg-require-alias "" } { dg-additional-sources "localalias-2.c" }`.
- Build configuration signal: `{ dg-do run } { dg-options "-Wstrict-aliasing=2 -fstrict-aliasing" } { dg-require-alias "" } { dg-additional-sources "localalias-2.c" }`.
- Any reachable `abort` call is a negative runtime signal, so successful execution proves the optimized program still respects the testcase invariant.
