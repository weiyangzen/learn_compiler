# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-cmpsd-1.c

## Purpose
This file exercises scalar double-precision compare-mask intrinsic behavior. The test validates runtime results against scalar reference logic.

## Important APIs/Data Structures
- Headers: `math.h`.
- Local entry points/helpers: `check`, `TEST`.
- Preprocessor helpers/macros: `CMP`.
- Notable scalar/vector types: `__m128d`.

## Control Flow
- The runtime harness calls the per-file test entry point, which builds inputs, invokes an intrinsic or helper, stores the result back to memory, and compares it with a scalar or bitwise reference.

## Dependencies
- Effective-target requirements: `sse2`, `c99_runtime`.
- Primary compiler options: `-O2 -msse2 -std=c99`.

## Integration Points
- The testcase integrates with GCC mainly through target-specific vector/intrinsic syntax and DejaGnu directives rather than through project-local helper code.

## Risks
- Coverage is intentionally narrow: these runtime tests usually validate one intrinsic family or one regression shape with hand-picked inputs rather than exhaustive numerical edge cases.

## Test/Build Signals
- Mode: `run`.
- Required effective targets: `sse2`, `c99_runtime`.
- Key compile flags: `-O2 -msse2 -std=c99`.
