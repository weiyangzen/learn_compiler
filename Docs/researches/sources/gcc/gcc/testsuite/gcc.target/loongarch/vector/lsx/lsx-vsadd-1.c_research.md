# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsadd-1.c

## Purpose
This file primarily tests signed saturating addition for LSX at byte, halfword, and word widths. It verifies that `__lsx_vsadd_*` clamps overflows to signed lane limits instead of wrapping.

## Important APIs/data structures
- `__m128i` is used for both operands and expected/output vectors.
- Main tested intrinsics are `__lsx_vsadd_b`, `__lsx_vsadd_h`, and `__lsx_vsadd_w`.
- The file also contains trailing `__lsx_vadd_d` cases, which are plain adds rather than saturating adds.
- `ASSERTEQ_64` validates all vector results.

## Control flow
`main` proceeds as a long sequence of binary-operation checks. Each case sets two input vectors, precomputes the expected result, executes one addition intrinsic, and asserts. The operand patterns cover zeros, all-ones values, mixed signed-looking constants, and combinations intended to hit positive and negative saturation boundaries.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- Standard LSX compile options

## Integration points
This file belongs to the LSX arithmetic regression set. It shares the harness and operand-construction style used throughout the LoongArch tests and is paired with `lsx-vsadd-2.c`, which covers the unsigned saturating variants.

## Risks
- The trailing `__lsx_vadd_d` coverage is a notable anomaly: it does not match the filename or the saturating-add theme. That suggests copy/paste drift or intentional piggyback coverage that is not documented.
- Because expected values are hardcoded, signed saturation boundaries must be interpreted correctly by the maintainer.
- There is no dedicated `vsadd_d` saturating-64-bit coverage in this file; plain `vadd_d` is not a substitute.

## Test/build signals
- Positive signal: dense runtime coverage for signed byte, halfword, and word saturation behavior.
- Negative signal: mixed-in `__lsx_vadd_d` cases reduce thematic clarity and may hide a missing dedicated test.
- Build signal: requires LSX-enabled compilation and the shared assertion harness.
