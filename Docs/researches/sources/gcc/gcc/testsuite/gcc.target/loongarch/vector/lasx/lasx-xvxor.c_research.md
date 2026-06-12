# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvxor.c

## Purpose
This runtime test verifies the plain vector XOR intrinsic `__lasx_xvxor_v`. It checks that bitwise XOR behaves correctly across full 256-bit vectors for zero, all-ones, and mixed literal inputs.

## Important APIs/Data Structures
- `__m256i` is the meaningful vector type; floating vector locals are present but unused.
- `__lasx_xvxor_v` is the only intrinsic under direct test.
- `ASSERTEQ_64` is used to compare the full result vector in 64-bit chunks.

## Control Flow
- `main` declares the common intrinsic-test scratch variables.
- Each block seeds `op0`, `op1`, and the expected result, calls `__lasx_xvxor_v`, and asserts equality.
- Cases cover identity with zero, inversion by XOR with all ones, and sparse-bit toggling patterns.

## Dependencies
- `<lasxintrin.h>`.
- `../simd_correctness_check.h`.
- LASX compilation and disabled strict-aliasing assumptions.

## Integration Points
- Execute test in the LoongArch LASX intrinsic suite.
- Gives a direct semantic guard for the header-level XOR intrinsic independent of auto-vectorization.
- Shares infrastructure and style with the larger intrinsic smoke tests.

## Risks
- The test proves intrinsic semantics only for the listed constants.
- The presence of many unused template locals reduces readability and can distract from the active XOR cases.
- Any mismatch in expected constants can be hard to audit because results are expressed as raw hexadecimal lanes.

## Test/Build Signals
- `dg-options "-mlasx -w -fno-strict-aliasing"`.
- Success means the executable returns `0` and no assertion macro fires.
- No compile-time assembly checks are requested.
