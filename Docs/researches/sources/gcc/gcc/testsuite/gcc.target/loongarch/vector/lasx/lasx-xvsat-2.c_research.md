# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsat-2.c

## Purpose
This file is the unsigned counterpart to `lasx-xvsat-1.c`. It validates `__lasx_xvsat_bu`, `__lasx_xvsat_hu`, `__lasx_xvsat_wu`, and `__lasx_xvsat_du`, checking that values are clamped into the unsigned range dictated by the immediate bound for each element width.

## Important APIs/Data Structures
- `__m256i`: shared vector storage for inputs, expected outputs, and intrinsic results.
- `__lasx_xvsat_bu/hu/wu/du(vec, imm)`: unsigned saturation intrinsics for byte, halfword, word, and doubleword lanes.
- `ASSERTEQ_64(__LINE__, expected, actual)`: common 64-bit-chunk comparison macro.

The unsigned forms are especially sensitive to high-bit interpretation, so the test data includes many `0xffff...` and `0x8000...` style patterns.

## Control Flow
`main` is a serial case list grouped by lane width:
- Unsigned byte saturation.
- Unsigned halfword saturation.
- Unsigned word saturation.
- Unsigned doubleword saturation.

Every block follows the same pattern of literal initialization, intrinsic call, and assertion. The selected vectors probe zero preservation, already-in-range values, clamping to small maxima, and behavior when the source lane contains negative-looking bit patterns that should still be treated as large unsigned values.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `-mlasx -w -fno-strict-aliasing`

The source depends on correct unsigned interpretation by the intrinsic implementation and backend lowering.

## Integration Points
- GCC's LASX builtin interface for unsigned saturate instructions.
- LoongArch code generation for the immediate clamp operations.
- The testsuite harness that reports mismatches by source line.

The file complements the signed saturation coverage in `lasx-xvsat-1.c` and helps isolate signed-vs-unsigned backend mistakes.

## Risks
- Because the unsigned meaning is encoded only in the intrinsic name, the hex literals can be misread during maintenance.
- Immediate range handling is only covered for the manually chosen constants.
- The test remains target-specific and assumes the GCC vector layout and aliasing model used by this testsuite directory.

## Test/Build Signals
- Success: all unsigned saturation assertions pass and `main` returns `0`.
- Failure: the harness identifies the failing `__lasx_xvsat_*u` call by line number.
- Build signal: LASX support must be enabled or the intrinsics will fail to compile.
