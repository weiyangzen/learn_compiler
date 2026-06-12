# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-comisd-pr106113-2.c

## Purpose
This file exercises ordered scalar double-precision compare intrinsic behavior. It is part of the PR106113 regression coverage for NaN-sensitive compare lowering. The test validates runtime results against scalar reference logic.

## Important APIs/Data Structures
- Headers: `emmintrin.h`.
- Local entry points/helpers: `__attribute__`, `TEST`.
- Preprocessor helpers/macros: `CMP`.
- Notable scalar/vector types: `__m128d`.

## Control Flow
- The file contains 1 explicit `for` loop(s), typically to fill vectors, iterate over predicates, or compare each lane/result against a scalar expectation.
- The runtime harness calls the per-file test entry point, which builds inputs, invokes an intrinsic or helper, stores the result back to memory, and compares it with a scalar or bitwise reference.
- Failure handling is immediate: the test aborts on the first mismatch instead of producing a summarized report.

## Dependencies
- Effective-target requirements: `sse2`.
- Primary compiler options: `-O2 -msse2`.

## Integration Points
- The testcase exercises GCC through canonical x86 intrinsic headers, indirectly covering the builtin mappings and target-specific inline definitions those headers expose.

## Risks
- NaN and unordered comparison semantics are fragile; backend changes can keep compiling while silently changing the boolean result or branch strategy this regression is meant to pin down.

## Test/Build Signals
- Mode: `run`.
- Required effective targets: `sse2`.
- Key compile flags: `-O2 -msse2`.
- Runtime validation style: the executable aborts on the first mismatch, so a passing run is silent.
