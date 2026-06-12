# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vsubwod-1.c

## Purpose
This file checks signed widening subtraction on odd-numbered lanes. It complements the `vsubwev` coverage by ensuring GCC selects the odd-lane LSX operations and widens correctly before subtracting.

## Important APIs/Data Structures
The file uses `__m128i` and `ASSERTEQ_64`. The tested intrinsic family is `__lsx_vsubwod_h_b`, `__lsx_vsubwod_w_h`, `__lsx_vsubwod_d_w`, and `__lsx_vsubwod_q_d`.

## Control Flow
`main` is a straight-line list of case blocks. In each block, the code seeds the inputs with fixed bit patterns, invokes one odd-lane widening subtract intrinsic, and checks the result vector against the expected value.

## Dependencies
The dependencies are the standard LSX test components: `<lsxintrin.h>` and `../simd_correctness_check.h`. The file is compiled with `-mlsx -w -fno-strict-aliasing` so the pointer casts used for setup remain stable.

## Integration Points
The file exercises GCC machine-description coverage for odd-lane widening subtract instructions. It helps detect bugs where an even-lane pattern is selected accidentally or where sign extension is handled incorrectly.

## Risks
Odd-lane bugs can be masked if test vectors are too symmetric, so the literal data is important. Like the other intrinsic tests, this file checks semantic outputs and not the exact emitted assembly sequence.

## Test/Build Signals
The primary signal is runtime correctness under LSX-enabled compilation. Any mismatch reaches `ASSERTEQ_64`, prints a line-specific message, and aborts the test.
