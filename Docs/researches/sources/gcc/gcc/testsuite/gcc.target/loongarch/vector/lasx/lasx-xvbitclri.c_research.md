# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvbitclri.c

## Purpose
This file validates LASX immediate-index bit-clear intrinsics, checking that GCC lowers `xvbitclri.*` correctly for byte, halfword, word, and doubleword lanes. It focuses on constant-bit-position forms rather than register-supplied selectors.

## Important APIs/data structures
- `__lasx_xvbitclri_b`, `__lasx_xvbitclri_h`, `__lasx_xvbitclri_w`, `__lasx_xvbitclri_d`: immediate-form LASX intrinsics under test.
- `__m256i`: vector storage for operand and expected/result values.
- `ASSERTEQ_64(__LINE__, expected, actual)`: result comparison macro from `simd_correctness_check.h`.
- Immediate literals such as `0x0`, `0x1f`, `0x35`, and `0xb`: these are the key data inputs because the file exists to verify compile-time immediate handling.

## Control flow
`main` performs a long series of fixed test cases with no dynamic control flow. For each case, it initializes `__m256i_op0` and `__m256i_result`, calls one `__lasx_xvbitclri_*` intrinsic with a compile-time immediate, and verifies the returned vector. The 45 assertions cover zero inputs, already-clear bits, mixed-value vectors, and edge-position immediates near per-element width boundaries.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC DejaGnu support for the `dg-options` directive and LoongArch LASX code generation

## Integration points
The test contributes to GCC's LoongArch LASX regression suite and specifically stresses builtin expansion for immediate operands. Because the bit position is encoded in the intrinsic argument list as a literal, this file also acts as a guard against frontend or middle-end mistakes that could reject, misencode, or fold immediate-index operations incorrectly.

## Risks
- Immediate coverage is selective; not every representable lane-local bit index is tested.
- The file verifies final numerical behavior, not textual assembly, so an implementation could theoretically pass while using a suboptimal lowering strategy.
- Like neighboring tests, it relies on pointer-based lane initialization and on `-fno-strict-aliasing` to keep that setup stable.

## Test/build signals
- Build signal: successful compilation with `-mlasx` implies the immediate-form intrinsics are recognized for the target.
- Pass signal: all 45 `ASSERTEQ_64` checks must hold.
- Structural signal: the test spans `_b/_h/_w/_d` forms, making it the immediate counterpart to `lasx-xvbitclr.c`.
