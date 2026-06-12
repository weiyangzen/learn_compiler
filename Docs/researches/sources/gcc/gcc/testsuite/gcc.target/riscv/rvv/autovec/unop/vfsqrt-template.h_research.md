# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vfsqrt-template.h

## Purpose
Defines the reusable vectorizable sqrt kernels shared by the `vfsqrt` tests. The header keeps the hot loop tiny so compile-only and run-time variants can reuse the same source pattern.

## Important APIs/Data Structures
The public macro is `TEST_TYPE`, which emits `vsqrt_<TYPE>` functions calling sqrt builtins with type-specific suffixes. `TEST_ALL` materializes float and double versions by default.

## Control Flow
Each instantiated function is marked `noipa` and performs one counted loop from `0` to `n-1`, storing the builtin sqrt of each source element into the destination array.

## Dependencies
Headers/includes: `stdint-gcc.h`.

## Integration Points
The header is included by both compile-only scan tests and run-time correctness tests. Half-precision is deliberately not instantiated here so non-Zvfh run tests can still link the header safely.

## Risks
The header intentionally separates half-precision instantiation from the generic template. If a future test expects _Float16 here directly, it can silently introduce an unwanted extension dependency into unrelated translation units.

## Test/Build Signals
Test mode is `unspecified`. Scan/build signals: No explicit dg-final scan appears in the file.
