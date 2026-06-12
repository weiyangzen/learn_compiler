# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsat-1.c

## Purpose
This file validates signed saturation intrinsics for LSX. It checks that vector lane values are clamped into a signed range determined by the immediate operand for byte, halfword, word, and doubleword forms.

## Important APIs/data structures
- `__m128i` is the operand/result container.
- Tested intrinsics are `__lsx_vsat_b`, `__lsx_vsat_h`, `__lsx_vsat_w`, and `__lsx_vsat_d`.
- The immediate argument encodes the saturation bit-width.
- One incidental `__lsx_vpickve2gr_wu` call appears without an assertion.

## Control flow
`main` is a sequence of unary transformation checks. Each case initializes an input vector, invokes a signed saturation intrinsic with a chosen immediate, and compares against a hand-clamped expected vector. The tests cover zeros, all-ones values, obvious over-range positives and negatives, and mixed payloads where only some lanes should clamp.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX-target compile options in the file header

## Integration points
This file covers the signed half of the saturation family and pairs with `lsx-vsat-2.c`, which handles unsigned saturation. It is important for confirming GCC builtin lowering for immediate-controlled clamping operations.

## Risks
- Immediate-controlled saturation semantics are encoded only in expected literals, not explained in comments, so maintenance requires reconstructing the clamp range mentally.
- The stray scalar extraction call adds noise and no direct validation.
- The `vsat_d` coverage is relatively light compared with byte/halfword/word coverage.

## Test/build signals
- Positive signal: signed saturation checked across multiple immediate widths and lane sizes.
- Positive signal: values around clear clamp boundaries are included.
- Gap: no compile-fail tests for illegal immediate values and no scan-assembler verification.
