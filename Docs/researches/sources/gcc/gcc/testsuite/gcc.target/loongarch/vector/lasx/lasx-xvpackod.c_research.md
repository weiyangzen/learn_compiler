# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvpackod.c

## Purpose
This file validates the odd-lane pack LASX intrinsics by comparing hand-constructed expected vectors with the outputs of `__lasx_xvpackod_b`, `__lasx_xvpackod_h`, `__lasx_xvpackod_w`, and `__lasx_xvpackod_d`. It is the odd-lane companion to the even-pack test and focuses on semantic correctness rather than code-shape inspection.

## Important APIs/data structures
- `__m256i` carries all significant inputs, outputs, and expected values.
- `__lasx_xvpackod_b`, `__lasx_xvpackod_h`, `__lasx_xvpackod_w`, `__lasx_xvpackod_d` are the intrinsic APIs under test.
- `ASSERTEQ_64` is the vector comparison macro used after each intrinsic call.
- Vectors are assembled as four 64-bit words using casted stores into `__m256i` storage.
- The extra floating-point vector declarations are present but not materially used in the test logic.

## Control flow
`main` is a single linear stream of test cases. For each case, the source writes literal data into `op0`, `op1`, and `result`, calls one odd-pack intrinsic, and validates the produced vector immediately. Coverage comes from many literal patterns, including zero vectors, all-ones vectors, mixed signed-looking values, and boundary-like constants.

## Dependencies
- `lasxintrin.h` provides the LASX intrinsic declarations.
- `../simd_correctness_check.h` provides `ASSERTEQ_64`.
- The DejaGNU directive enables `-mlasx -w -fno-strict-aliasing`.
- The source depends on the local assertion harness to stop on mismatches.

## Integration points
The file integrates GCC's LASX intrinsic interface with the LoongArch vector testsuite harness. It checks that odd-pack builtins accept the expected operand types, lower to working code, and preserve documented lane-selection behavior as encoded by the expected vectors.

## Risks
- The test is entirely literal-driven, so maintenance cost is high and intent is harder to review than a generated reference model.
- Cast-based initialization is sensitive to host assumptions about 64-bit chunk layout and relies on the disabled strict-aliasing rule.
- The file gives broad spot coverage across instruction widths, but there is no abstraction that verifies all possible odd-lane index combinations.

## Test/build signals
- Build directive: `-mlasx -w -fno-strict-aliasing`.
- Runtime correctness signal: every intrinsic call is followed by `ASSERTEQ_64`.
- Structural signal: the source ends in `return 0;`, so a clean run implies all odd-pack comparisons passed.
