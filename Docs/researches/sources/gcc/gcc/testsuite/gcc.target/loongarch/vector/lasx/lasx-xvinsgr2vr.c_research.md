# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvinsgr2vr.c

## Purpose
This file checks scalar-to-vector insertion builtins for LASX. It verifies that `__lasx_xvinsgr2vr_w` and `__lasx_xvinsgr2vr_d` replace exactly one target lane with a general-register scalar while leaving the remaining lanes untouched.

## Important APIs/Data Structures
- `__m256i` stores the base vector, expected result, and actual result.
- `int_op1` and `long_op1` supply the scalar values inserted into word or doubleword lanes.
- The tested intrinsics are `__lasx_xvinsgr2vr_w(__m256i, int, imm)` and `__lasx_xvinsgr2vr_d(__m256i, long, imm)`.
- `ASSERTEQ_64` validates the full 256-bit post-insertion image.

## Control Flow
- `main` is a linear chain of insertion cases with no loops or branches.
- Each case initializes a vector, assigns one scalar source, prepares an expected result, calls either the word or doubleword insertion intrinsic with a literal lane index, and asserts equality.
- The immediate coverage spans multiple positions, including low and high word lanes and several doubleword lanes.
- Most cases are structured to make preservation visible: only one field changes in the expected vector, while the rest mirror the source vector exactly.

## Dependencies
- DejaGnu options: `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` for the LASX insertion intrinsics.
- `../simd_correctness_check.h` for runtime assertions.
- A runtime that can execute LASX code paths.

## Integration Points
- Exercises the interface between scalar SSA values and vector lane insertion builtins in the LoongArch backend.
- Complements vector-to-vector insertion coverage from neighboring tests by specifically targeting general-register inputs.
- Uses literal lane immediates, so it also indirectly checks builtin argument encoding for valid selector values.

## Risks
- The file covers valid lane immediates only; compile-time rejection of out-of-range selectors is not part of this test.
- Like the other runtime intrinsic tests, it does not verify which assembly form GCC emits.
- The numbering convention for lanes must be inferred from expected vectors, which can slow debugging if a failure occurs.

## Test/Build Signals
- The primary signal is runtime equality through `ASSERTEQ_64` across all cases.
- Cases include zero vectors, dense nonzero vectors, and selective high-lane inserts, which should expose lane-indexing regressions quickly.
- A pass is simply `main` returning `0` after all assertions succeed.
