# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvandi.c

## Purpose
This source tests the immediate-mask form of LASX vector AND, `__lasx_xvandi_b`. It verifies that GCC applies a byte-wise immediate mask correctly across the whole 256-bit vector and handles different immediate values without requiring a second vector operand.

## Important APIs/data structures
- `__m256i` is used for the input vector, output vector, and expected result vector.
- `__lasx_xvandi_b(__m256i_op0, imm)` is the only intrinsic under test.
- The immediate values vary across cases, including masks such as `0xe2`, `0x19`, `0x5b`, `0x3f`, `0xba`, `0x40`, and others.
- `ASSERTEQ_64(__LINE__, expected, actual)` validates the produced vector after each call.

## Control flow
- `main` is a straight sequence of setup-call-assert blocks.
- Most cases either mask zero vectors, all-ones vectors, or sparse literal patterns so the effect of the byte immediate is easy to infer from the expected constants.
- There is no control branching; each intrinsic call stands alone with its own immediate and its own expected packed result.

## Dependencies
- `lasxintrin.h` provides the intrinsic declaration and vector type.
- `../simd_correctness_check.h` provides the equality assertion macro.
- The file depends on LASX being enabled through the DejaGNU option line and on strict-aliasing being disabled for its initialization strategy.

## Integration points
- This test sits beside `lasx-xvand.c` and `lasx-xvandn.c` as part of the LASX boolean-operations cluster.
- It specifically exercises the immediate encoding path in GCC, which is a different lowering path than the register-register boolean intrinsics.
- Its output is consumed only by the testsuite pass/fail machinery.

## Risks
- Immediate-form bugs can be backend encoding bugs rather than arithmetic bugs, so failures here may indicate instruction selection or operand constraint issues that do not appear in `xvand_v`.
- The test only covers byte-immediate masking; it does not validate any assembler diagnostics for out-of-range immediates because all immediates are valid hard-coded constants.
- As in sibling files, the vector initialization method depends on aliasing-relaxed compilation.

## Test/build signals
- A successful build proves the compiler accepts the LASX immediate intrinsic forms on the configured target.
- A passing run confirms that each immediate mask produced the expected repeated byte-wise `AND` effect across all lanes.
- The variation in immediates gives this file value as an encoding regression test, not just a single-operation smoke test.

