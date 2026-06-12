# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-cmpss-1.c

## Purpose
This file exercises scalar single-precision compare-mask intrinsic behavior. The test validates runtime results against scalar reference logic.

## Important APIs/Data Structures
- Headers: `math.h`.
- Local entry points/helpers: `check`, `TEST`.
- Preprocessor helpers/macros: `CMP`.
- Notable scalar/vector types: `__m128`.

## Control Flow
- The file contains 1 explicit `for` loop(s), typically to fill vectors, iterate over predicates, or compare each lane/result against a scalar expectation.
- The runtime harness calls the per-file test entry point, which builds inputs, invokes an intrinsic or helper, stores the result back to memory, and compares it with a scalar or bitwise reference.

## Dependencies
- Effective-target requirements: `sse`, `c99_runtime`.
- Primary compiler options: `-O2 -msse -std=c99`.

## Integration Points
- The testcase integrates with GCC mainly through target-specific vector/intrinsic syntax and DejaGnu directives rather than through project-local helper code.

## Risks
- Coverage is intentionally narrow: these runtime tests usually validate one intrinsic family or one regression shape with hand-picked inputs rather than exhaustive numerical edge cases.

## Test/Build Signals
- Mode: `run`.
- Required effective targets: `sse`, `c99_runtime`.
- Key compile flags: `-O2 -msse -std=c99`.
