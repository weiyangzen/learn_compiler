# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfrstp.c

## Purpose
This file validates the non-immediate LASX `xvfrstp` byte and halfword forms. It exercises `__lasx_xvfrstp_h` and `__lasx_xvfrstp_b` with a range of packed integer-looking operand patterns and exact expected outputs, focusing on per-lane transformation behavior rather than numeric readability.

## Important APIs/Data Structures
- `__lasx_xvfrstp_h(__m256i, __m256i, __m256i)`
- `__lasx_xvfrstp_b(__m256i, __m256i, __m256i)`
- `__m256i` is the only meaningful vector type here.
- Inputs and expected outputs are written a lane block at a time via 64-bit stores into the vector object.
- `ASSERTEQ_64(__LINE__, expected, actual)` compares the resulting 64-bit chunks.

## Control Flow
`main` is a sequence of fixtures. Each fixture initializes three `__m256i` operands, writes an expected `__m256i_result`, invokes either the byte or halfword intrinsic, and asserts equality. The file alternates between `_h` and `_b` cases to cover both widths under zero, all-ones, mixed-sign, and patterned inputs.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu directive: `/* { dg-options "-mlasx -w -fno-strict-aliasing" } */`

## Integration Points
This test is part of the LASX target testsuite for GCC. It relies on the standard LoongArch intrinsic declarations and the shared SIMD assertion harness, and it contributes regression coverage for `xvfrstp` lowering on LoongArch backends.

## Risks
- The ISA meaning of `xvfrstp` is not documented in the file, so the test is maintainable only if readers already know the instruction family.
- Expected outputs often differ by small embedded constants such as `0x8` or `0x10`, making human review error-prone.
- The test uses raw 64-bit packed writes into vectors, which is efficient for fixtures but obscures logical lane boundaries.

## Test/Build Signals
- Build signal: must compile only when LASX intrinsics are available.
- Runtime signal: every fixture must produce exact packed 64-bit output matches.
- Coverage signal: cases exercise zero vectors, repeated byte patterns, negative packed values, and operand combinations that appear intended to stress width-specific behavior.
