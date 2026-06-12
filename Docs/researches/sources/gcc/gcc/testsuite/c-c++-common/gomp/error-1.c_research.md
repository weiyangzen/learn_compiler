# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/error-1.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite tests the `omp error` directive’s syntax, severity handling, and diagnostic emission. It uses `error-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `error`. Local helper/API symbols: `foo`. Important types or type aliases: `S`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `error`, then check 16 expected compile-time errors, 4 expected warnings.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
The file encodes 16 expected `dg-error` diagnostics. It also tracks 4 expected warnings.
