# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-36.c

## Purpose
Acts as a compile-only straight-line program vectorization test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It exercises one or more straight-line statement groups inside a counted loop and checks the expected SLP dump markers.

## Important APIs/Data Structures
- Named functions in the file are `test_1`, `test_2`, `test_3`
- Important compile-time parameters include `#define N 32`.

## Control Flow
- The file contains 6 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.

## Dependencies
- Target gating depends on `dg-require-effective-target vect_int`; `dg-require-effective-target vect_shift`

## Integration Points
- Integration is primarily through the GCC testsuite harness, which compiles this source under DejaGnu and inspects the resulting vectorizer dumps for the expected markers.

## Risks
- The biggest risk is brittleness of dump-based assertions: diagnostics, loop counts, or helper opcodes may change when GCC learns a new but still-correct vectorization strategy.

## Test/Build Signals
- Mode is defined by `dg-do compile`.
