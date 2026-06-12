# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vnot-template.h

## Purpose
Defines the reusable bitwise-not kernels for signed and unsigned integer vectors used by the `vnot` tests.

## Important APIs/Data Structures
The macro `TEST_TYPE` emits `vnot_<TYPE>` workers for int8/16/32/64 and uint8/16/32/64. Each worker implements one loop around `~a[i]`.

## Control Flow
After macro expansion, each generated function iterates over `n` elements, computes bitwise complement, and stores into the destination array.

## Dependencies
Headers/includes: `stdint-gcc.h`.

## Integration Points
This header is the common implementation source for both compile-only assembly scans and runtime correctness checks.

## Risks
Coverage is intentionally limited to integer types. If future changes add boolean masks or narrower promotion-sensitive cases, the current template will not expose them.

## Test/Build Signals
Test mode is `unspecified`. Scan/build signals: No explicit dg-final scan appears in the file.
