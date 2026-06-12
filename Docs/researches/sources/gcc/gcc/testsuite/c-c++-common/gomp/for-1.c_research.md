# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/for-1.c

## Purpose
This compile-only acceptance test in GCC's `c-c++-common/gomp` suite covers canonical loop recognition and lowering for `omp for` schedules and increments. It uses `for-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `for`, `single`, `simd`. Local helper/API symbols: `foo`, `bar`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `for`, `single`, `simd`, then check no explicit diagnostic or dump assertions.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
Loop-canonicalization and nesting diagnostics are sensitive to parser changes, especially around labels, attributes, and side statements in intervening code.

## Test/Build Signals

