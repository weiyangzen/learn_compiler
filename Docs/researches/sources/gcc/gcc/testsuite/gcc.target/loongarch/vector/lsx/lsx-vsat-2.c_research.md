# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsat-2.c

## Purpose
This file tests unsigned saturation intrinsics for LSX. It verifies that input lanes are clamped into an unsigned range derived from the immediate operand for byte, halfword, word, and doubleword variants.

## Important APIs/data structures
- `__m128i` holds source, expected, and actual vectors.
- Main intrinsics are `__lsx_vsat_bu`, `__lsx_vsat_hu`, `__lsx_vsat_wu`, and `__lsx_vsat_du`.
- `ASSERTEQ_64` is used for every observed result.
- The immediate operand defines the allowed unsigned bit range for each saturation operation.

## Control flow
The file is a flat run of unary test cases. Each case sets one vector operand, invokes the relevant unsigned saturation intrinsic with a literal immediate, and asserts equality with a precomputed expected vector. The cases cover zero inputs, small in-range values, large over-range values, all-ones vectors, and mixed constants chosen to show selective per-lane clamping.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- Standard LSX testsuite compile options

## Integration points
This file is the unsigned counterpart to `lsx-vsat-1.c` and extends the LSX arithmetic/normalization coverage within the GCC LoongArch testsuite. The `du` cases are especially relevant because they cover wide-lane saturation behavior that is less obvious from the narrower tests.

## Risks
- The meaning of the immediate saturation width is implicit; without comments, future maintainers must infer the clamp range from expected literals.
- Coverage is functional only; it does not assert a specific instruction encoding.
- As with neighboring tests, hardcoded expected vectors are compact but tedious to audit manually.

## Test/build signals
- Positive signal: exercises unsigned saturation across `bu`, `hu`, `wu`, and `du`.
- Positive signal: includes strong boundary cases such as all-ones inputs and narrow immediate widths that force visible clamping.
- Gap: no negative compile-time tests for invalid immediate arguments.
