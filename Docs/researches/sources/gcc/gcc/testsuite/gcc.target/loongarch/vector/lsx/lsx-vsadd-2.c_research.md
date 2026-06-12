# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsadd-2.c

## Purpose
This file tests the unsigned saturating-add intrinsics for LSX. It verifies that byte, halfword, and word additions clamp at the unsigned maximum instead of wrapping on overflow.

## Important APIs/data structures
- `__m128i` represents both operands and expected/output vectors.
- Tested intrinsics are `__lsx_vsadd_bu`, `__lsx_vsadd_hu`, and `__lsx_vsadd_wu`.
- There is one incidental `__lsx_vpickve2gr_h` call whose result is not asserted.
- `ASSERTEQ_64` compares results.

## Control flow
The file is a straight-line battery of two-operand arithmetic tests. Each block initializes operand vectors, invokes an unsigned saturating add, and compares against a literal expected vector. Cases include zero plus value, value plus value, max-value saturation, and asymmetric mixed constants that stress byte, halfword, and word overflow boundaries.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU options `-mlsx -w -fno-strict-aliasing`

## Integration points
This is the unsigned companion to `lsx-vsadd-1.c`. It contributes arithmetic overflow coverage to the LSX target suite and uses the same shared vector harness as the rest of the directory.

## Risks
- The unasserted scalar extraction call is likely leftover scaffolding and does not improve confidence.
- Hardcoded unsigned saturation outcomes are easy to get subtly wrong without a reference implementation.
- The file stops at word width; if a 64-bit unsigned saturating add variant exists elsewhere, it is not covered here.

## Test/build signals
- Positive signal: repeated overflow and non-overflow cases across `bu`, `hu`, and `wu`.
- Positive signal: includes maxed-out lanes where saturation should be unmistakable.
- Gap: no assembler scan or invalid-operand coverage.
