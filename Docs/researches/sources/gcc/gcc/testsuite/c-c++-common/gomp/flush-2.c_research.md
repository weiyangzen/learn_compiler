# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/flush-2.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite checks `flush` parsing and, for the positive case, the fence builtins emitted in lowering. It uses `flush-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `flush`. Local helper/API symbols: `foo`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `flush`, then check 6 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
The file encodes 6 expected `dg-error` diagnostics.
