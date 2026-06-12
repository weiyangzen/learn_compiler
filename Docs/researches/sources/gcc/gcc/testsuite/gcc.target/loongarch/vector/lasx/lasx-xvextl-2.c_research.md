# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvextl-2.c

## Purpose
This file is the unsigned companion to `lasx-xvextl-1.c`. It validates `__lasx_xvextl_qu_du`, checking lower-half extraction/widening from unsigned doubleword lanes into quadword-style positions.

## Important APIs/Data Structures
- `__lasx_xvextl_qu_du(__m256i)`: the sole intrinsic under test.
- `__m256i`: source/result container.
- `ASSERTEQ_64`: expected-vs-actual vector comparison helper.
- The expected vectors reveal zero-extension behavior by keeping widened upper parts clear.

## Control Flow
- `main` executes thirteen fixed cases in sequence.
- Every case writes one input vector and one expected vector, calls `__lasx_xvextl_qu_du`, and checks equality immediately.
- The data set covers zeros, all-ones, `0x8000000000000000`, small positive constants, and mixed patterns that distinguish unsigned widening from signed widening.

## Dependencies
- `-mlasx -w -fno-strict-aliasing` from the DejaGnu file directive.
- `<lasxintrin.h>` for the intrinsic declaration.
- `../simd_correctness_check.h` for `ASSERTEQ_64`.

## Integration Points
- Complements `lasx-xvextl-1.c` by validating the unsigned lower-half extension path.
- Helps verify GCC keeps the signed/unsigned split correct for `xvextl` builtins at the widest element sizes in this subset.
- Follows the same assertion-driven runtime style as neighboring LASX tests.

## Risks
- The semantic distinction between lower-half extraction and simple data movement is visible only through the expected vector layout, not through comments.
- As a value-based test, it does not independently verify instruction selection or encoding.
- The intrinsic family is only sampled through chosen constants, so full lane-state coverage is still incomplete.

## Test/Build Signals
- `-mlasx` is the required target feature flag.
- Passing means every `ASSERTEQ_64` succeeds and the process returns `0`.
- The presence of unsigned-sensitive values like `0xffffffffffffffff` and `0x8000000000000000` gives the file useful zero-extension regression value.
