# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/critical-2.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite covers parsing and semantic checks for `critical` names and `hint` clauses. It uses `critical-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `critical`. Local helper/API symbols: `foo`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `critical`, then check 2 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
The file encodes 2 expected `dg-error` diagnostics.
