# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfrstpi.c

## Purpose
This file tests the immediate-operand forms of the LASX `xvfrstp` instructions. It covers both halfword and byte variants and varies the literal immediate argument across many values to ensure the encoded control field is interpreted correctly.

## Important APIs/Data Structures
- `__lasx_xvfrstpi_h(__m256i, __m256i, imm)`
- `__lasx_xvfrstpi_b(__m256i, __m256i, imm)`
- `__m256i` stores the packed operands and results.
- Expected values are populated using 64-bit stores into the vector object.
- `ASSERTEQ_64(__LINE__, expected, actual)` is used after every intrinsic call.

## Control Flow
The file is a straight-line run of immediate-form test cases. Each case:
1. Initializes operand vectors `op0` and `op1`.
2. Initializes the expected packed result.
3. Calls either the byte or halfword immediate intrinsic with a literal immediate such as `0x10`, `0x17`, `0x6`, or `0x1f`.
4. Verifies the returned vector exactly.

The control structure is intentionally simple so that a failure maps directly back to a particular immediate value.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu directive: `/* { dg-options "-mlasx -w -fno-strict-aliasing" } */`

## Integration Points
This source is wired into GCC's LoongArch LASX regression coverage. It specifically complements `lasx-xvfrstp.c` by checking the immediate-encoded forms instead of the three-operand non-immediate forms.

## Risks
- Immediate semantics are entirely implicit; without ISA reference material, the significance of a failing literal is not obvious.
- The file mixes many different immediates and packed patterns, so accidental fixture mistakes are possible.
- As in adjacent tests, vector initialization relies on pointer punning and hand-written hex payloads.

## Test/Build Signals
- Build signal: successful compilation with LASX enabled proves the immediate intrinsics are available.
- Runtime signal: exact equality across all 64-bit chunks for each immediate form.
- Coverage signal: the file intentionally spans many immediate encodings and multiple input styles, which makes it useful for catching instruction-encoding or operand-lowering bugs.
