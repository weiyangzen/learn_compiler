# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vreplgr2vr.c

## Purpose
This file tests LSX "replicate general register to vector register" intrinsics. It verifies that scalar byte, halfword, word, and doubleword values are broadcast across all lanes of a 128-bit vector with the expected truncation or sign-preserving bit pattern for each width.

## Important APIs/data structures
- Scalar sources are provided through `int_op0` and `long_op0`.
- `__lsx_vreplgr2vr_b`, `h`, `w`, and `d` are the tested intrinsics.
- `__m128i` carries expected and actual vector outputs.
- `ASSERTEQ_64` validates the full vector result.

## Control flow
The file is a straight-line broadcast test. Each block assigns one scalar source, fills the expected vector literal, invokes the corresponding replication intrinsic, and asserts equality. The cases cover zeros, all ones, byte-sized values like `0xff`, lane-filling patterns like `0x20202020`, and 64-bit payloads intended to stay intact in the `d` variant.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX-specific DejaGNU options

## Integration points
This test covers the scalar-to-vector ingress path for LSX intrinsics. It integrates with the common testsuite harness and complements the `vreplve` and `vreplvei` files, which test element replication from an existing vector instead of from a scalar register.

## Risks
- Broadcast expectations are manually encoded, so truncation rules for the narrower forms must remain aligned with the actual intrinsic contract.
- The file contains lots of inherited unused local declarations, which adds noise without improving coverage.
- There is no explicit check that the backend uses a dedicated broadcast instruction instead of a slower synthesized sequence.

## Test/build signals
- Positive signal: all four replication widths are exercised repeatedly.
- Positive signal: test cases include truncation-sensitive inputs such as `0x400`, `0xff`, and all-ones values.
- Gap: no separate compile-only or scan-assembler verification.
