# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvrotri.c

## Purpose
This file tests the immediate-form LASX rotate-right intrinsics. It checks that `__lasx_xvrotri_b`, `__lasx_xvrotri_h`, `__lasx_xvrotri_w`, and `__lasx_xvrotri_d` rotate each element correctly when the rotation amount is encoded as an immediate constant instead of taken from another vector.

## Important APIs/Data Structures
- `__m256i`: the active vector type used for all checked inputs and outputs.
- `__lasx_xvrotri_b/h/w/d(vec, imm)`: immediate rotate-right intrinsics for byte, halfword, word, and doubleword lanes.
- `ASSERTEQ_64(__LINE__, expected, actual)`: vector comparison helper from the shared harness.
- Raw lane population through `unsigned long *` casts, matching the rest of the LASX testsuite style.

## Control Flow
`main` is a serial list of independent cases. For each case it:
1. Fills `__m256i_op0` with a literal bit pattern.
2. Fills `__m256i_result` with the expected rotated value.
3. Invokes one `__lasx_xvrotri_*` intrinsic with a compile-time immediate.
4. Verifies the result.

The file deliberately uses immediates that are zero, small, lane-width-sized, and larger than the nominal element width. That makes it useful for catching mistakes in constant encoding or masking behavior in the compiler backend.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options: `-mlasx -w -fno-strict-aliasing`

The source depends on the compiler accepting intrinsic immediates as constants and lowering them into the correct LASX rotate-immediate instructions.

## Integration Points
- GCC frontend/builtin handling for LASX immediate intrinsics.
- LoongArch LASX code generation, especially immediate field handling.
- Shared SIMD correctness infrastructure used across this testsuite directory.

Unlike the variable-rotate file, this source isolates bugs that only appear when the shift count is embedded in the instruction encoding.

## Risks
- If backend masking semantics change or are misunderstood, literal expectations here can become stale.
- The test does not abstract over immediates, so coverage depends entirely on the manually chosen constants.
- The same aliasing and lane-order assumptions from the shared template apply here as well.

## Test/Build Signals
- Success: every immediate-form rotate case matches the expected vector and `main` returns `0`.
- Failure: the harness reports the source line for the failing intrinsic call.
- Build regression signal: rejection of an intrinsic or immediate constant indicates a frontend/target mismatch before runtime is even reached.
