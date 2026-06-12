# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfrstp.c

## Purpose
This file tests LSX vector "first set/restore position" style byte and halfword operations through `__lsx_vfrstp_b` and `__lsx_vfrstp_h`. It appears aimed at validating bit-manipulation semantics on integer vectors rather than floating-point math.

## Important APIs/Data Structures
- `__lsx_vfrstp_b(__m128i, __m128i, __m128i)`: byte-granular variant.
- `__lsx_vfrstp_h(__m128i, __m128i, __m128i)`: halfword-granular variant.
- `__m128i`: integer vector type used for all operands and results.
- `ASSERTEQ_64(__LINE__, expected, actual)`: compares two 64-bit halves of the integer vector.
- Raw `unsigned long *` writes build exact 128-bit operand states.

## Control Flow
- `main` uses the common LSX test scaffold but only the integer-vector path matters.
- Cases alternate between the byte and halfword forms.
- Each case initializes three `__m128i` operands and one expected result, calls the intrinsic, and asserts immediately.
- The file is a flat sequence of regression cases with no loops or helper abstractions.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite `dg-options`.

## Integration Points
- Integrated into the LoongArch LSX target testsuite, but unlike many neighboring files it targets integer bit-manipulation intrinsics.
- Uses the same assertion harness as the floating-point tests, showing the harness is generic across vector element types.
- Covers both width variants in one source, likely matching shared backend expansion logic.

## Risks
- The semantics of `vfrstp_*` are not self-evident from the file alone; understanding intent requires prior LSX intrinsic knowledge.
- The expected outputs often differ by one lane fragment or marker bit, making the test effective for regressions but hard to read.
- The file name hides the dual-operation coverage (`_b` and `_h`).

## Test/Build Signals
- Built with `-mlsx -w -fno-strict-aliasing`.
- All validation is through `ASSERTEQ_64` on integer vectors.
- Passing means GCC recognizes and lowers both `vfrstp_b` and `vfrstp_h` consistently with the encoded expected bit patterns.
