# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/has-include-1.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite ensures preprocessor-only operators such as `__has_include` are rejected in ordinary OpenMP expressions. It uses `has-include-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `parallel`. Local helper/API symbols: `foo`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `parallel`, then check 1 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
`dg-do` directives request `compile`. The file encodes 1 expected `dg-error` diagnostics.
