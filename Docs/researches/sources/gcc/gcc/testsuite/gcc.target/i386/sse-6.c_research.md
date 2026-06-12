# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-6.c

## Purpose
This file exercises an SSE/SSE2 backend regression scenario. The test validates runtime results against scalar reference logic.

## Important APIs/Data Structures
- Headers: `sse2-check.h`, `emmintrin.h`, `string.h`.
- Local entry points/helpers: `sse2_test`, `__attribute__`, `dump128_16`, `dump128_32`, `dump128_64`, `dump128_128`, `check`.
- Preprocessor helpers/macros: `SHIFT`.
- Notable scalar/vector types: `__m128i`, `__m64`.

## Control Flow
- The file contains 6 explicit `for` loop(s), typically to fill vectors, iterate over predicates, or compare each lane/result against a scalar expectation.
- The runtime harness calls the per-file test entry point, which builds inputs, invokes an intrinsic or helper, stores the result back to memory, and compares it with a scalar or bitwise reference.
- Failure handling is immediate: the test aborts on the first mismatch instead of producing a summarized report.

## Dependencies
- Effective-target requirements: `sse2`.
- Primary compiler options: `-O2 -msse2`.

## Integration Points
- The file plugs into the shared SSE/SSE2 runtime harness, so it depends on common union-check helpers, CPUID gating, and the testsuite run driver.
- The testcase exercises GCC through canonical x86 intrinsic headers, indirectly covering the builtin mappings and target-specific inline definitions those headers expose.

## Risks
- Coverage is intentionally narrow: these runtime tests usually validate one intrinsic family or one regression shape with hand-picked inputs rather than exhaustive numerical edge cases.

## Test/Build Signals
- Mode: `run`.
- Required effective targets: `sse2`.
- Key compile flags: `-O2 -msse2`.
- Runtime validation style: the executable aborts on the first mismatch, so a passing run is silent.
