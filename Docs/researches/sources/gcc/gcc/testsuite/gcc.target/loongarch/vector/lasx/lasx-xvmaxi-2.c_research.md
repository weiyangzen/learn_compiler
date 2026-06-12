# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvmaxi-2.c

## Purpose
This file validates the unsigned LASX max-with-immediate intrinsics. It ensures GCC performs per-lane unsigned comparisons against literal immediates for byte, halfword, word, and doubleword widths.

## Important APIs/Data Structures
- `__m256i` is the sole active data structure for vector inputs, expected results, and outputs.
- `__lasx_xvmaxi_bu`, `__lasx_xvmaxi_hu`, `__lasx_xvmaxi_wu`, and `__lasx_xvmaxi_du` are the unsigned immediate max intrinsics under test.
- The immediates are written in hexadecimal and stay non-negative, matching the unsigned builtin family.
- `ASSERTEQ_64` compares output vectors with expected packed 64-bit values.

## Control Flow
- `main` is a straight-line list of test scenarios.
- Each scenario initializes one input vector and one expected vector, calls a single unsigned immediate max intrinsic, and checks the result.
- Cases are grouped by width: byte-unsigned immediate, halfword-unsigned immediate, word-unsigned immediate, and doubleword-unsigned immediate.
- Many blocks use zero vectors so the immediate should dominate every lane, while others mix larger packed values to confirm the immediate only replaces smaller unsigned lanes.

## Dependencies
- `lasxintrin.h` defines the LASX immediate intrinsics and vector types.
- `simd_correctness_check.h` defines the runtime assertion helper.
- The `dg-options` flags are required for LASX enablement and for the low-level initialization pattern used throughout the test.

## Integration Points
- This file extends the LoongArch LASX max coverage from register-register forms to register-immediate forms in the unsigned domain.
- It exercises compiler paths where immediates must satisfy builtin constraints and be encoded correctly for each element width.
- It complements `lasx-xvmaxi-1.c`, helping distinguish signed-immediate and unsigned-immediate regressions.

## Risks
- Unsigned immediate semantics can be easy to confuse with signed immediate semantics, especially because the source uses raw packed constants rather than named lane arrays.
- The test is broad across widths but still finite; edge values beyond those sampled could regress without detection.
- Some cases are repetitive zero-baseline checks, which are useful for constraint coverage but not highly descriptive when failures occur.

## Test/Build Signals
- Runtime pass indicates that each unsigned immediate max builtin produced the expected packed vector results.
- Failing assertions identify the exact source line for the mismatched case.
- Compile-time success is also meaningful because these intrinsics require valid constant immediates and proper LASX builtin availability.
