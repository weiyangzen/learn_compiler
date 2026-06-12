# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvsrlrn.c

## Purpose
This file validates the narrowing `xvsrlrn` LASX intrinsics, which combine logical right shift with rounding and a reduction from wider lanes to narrower lanes. The test focuses on whether both the arithmetic effect and the packing/narrowing layout are correct.

## Important APIs/Data Structures
- `__lasx_xvsrlrn_b_h`, `__lasx_xvsrlrn_h_w`, `__lasx_xvsrlrn_w_d`: tested narrowing intrinsics.
- `__m256i`: vector container used for both wide-lane inputs and narrowed outputs.
- `ASSERTEQ_64(__LINE__, expected, actual)`: shared assertion macro.
- Explicit 64-bit stores into vector storage: these reveal that the test reasons about exact packed output placement, not just scalar lane values.

## Control Flow
- `main` uses the standard GCC LASX test scaffold.
- Every block builds `op0`, `op1`, and `result`, calls one narrowing intrinsic, and immediately compares the full vector result.
- The repeated pattern is especially important here because the output layout changes with narrowing; many expected vectors contain zeroed sections where only part of the 256-bit register carries packed results.
- The file completes after 26 assertion sites and returns `0`.

## Dependencies
- `lasxintrin.h` for LASX intrinsic entry points and vector types.
- `../simd_correctness_check.h` for equality checking and failure reporting.
- DejaGNU compile options enable LASX and preserve the aliasing assumptions used by the initialization style.

## Integration Points
- This test covers the vector-count narrowing path, complementing both plain rounded shifts (`xvsrlr`) and immediate narrowing rounded shifts (`xvsrlrni`).
- It integrates into the LoongArch LASX runtime tests as one semantic check for GCC intrinsic support.
- The file stresses how shifted wide lanes are packed back into narrower lanes, which is an integration point between semantic lowering and vector lane arrangement.

## Risks
- Coverage is concentrated on `b_h`, `h_w`, and `w_d`; any other related forms would need separate files.
- Packing expectations are encoded manually, so layout mistakes in the expected constants are possible.
- The test does not check code generation details such as whether GCC selected the exact intended instruction form.
- Unused temporary declarations are inherited boilerplate and can distract from the actual test logic.

## Test/Build Signals
- Build signal: successful compile under `-mlasx -w -fno-strict-aliasing`.
- Runtime signal: 26 `ASSERTEQ_64` checks guard narrowing behavior after each intrinsic invocation.
- Coverage signal: the cases include zero vectors, all-ones inputs, negative-looking bit patterns treated as logical data, nonzero shift masks, and observable packing into only portions of the destination vector.
