# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-prefetch-1.c

## Purpose
Testsuite role: `run`. It verifies valid and invalid locality/read-write immediates for `__builtin_prefetch` during a benign runtime execution.

## Important APIs/Data Structures
Separates `good` and `bad` call sites to verify accepted and range-corrected `__builtin_prefetch` immediates. Defined functions: good, bad, main. Harness directives present: dg-do, dg-warning.

## Control Flow
Execution is split between `good`, which issues valid prefetch hints, and `bad`, which issues out-of-range constants that should be rewritten to zero with warnings. `main` calls both and exits.

## Dependencies
Calls or references libc-style entry points such as exit.

## Integration Points
The file participates in the `gcc.dg` DejaGnu harness and validates a narrow builtin-related compiler path.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: invalid second argument to '__builtin_prefetch'; using zero, invalid third argument to '__builtin_prefetch'; using zero.

## Test/Build Signals
Primary mode: run.
