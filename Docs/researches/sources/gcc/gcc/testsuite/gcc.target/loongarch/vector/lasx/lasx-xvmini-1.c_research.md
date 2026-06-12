# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvmini-1.c

## Purpose
This file tests signed LASX vector minimum-with-immediate intrinsics. It checks that each lane is clamped downward against a signed immediate for byte, halfword, word, and doubleword widths.

## Important APIs/Data Structures
- `__m256i` is the only vector type actively used in the test logic.
- `__lasx_xvmini_b`, `__lasx_xvmini_h`, `__lasx_xvmini_w`, and `__lasx_xvmini_d` are the signed immediate min intrinsics under test.
- The immediate operands include positive and negative values, which is important for signed min semantics and immediate encoding coverage.
- `ASSERTEQ_64` validates the computed vectors.

## Control Flow
- `main` is a flat sequence of constant-driven checks.
- Each check writes an input vector and expected output vector, calls one `xvmini_*` intrinsic with a literal immediate, and asserts the result.
- Cases are grouped by width: byte immediates first, then halfword, word, and doubleword immediates.
- The test patterns show two recurring scenarios: zero inputs that should be replaced by a negative immediate, and mixed-value inputs where only lanes above the immediate are reduced.

## Dependencies
- `lasxintrin.h` supplies the signed immediate min builtins and vector type declarations.
- `../simd_correctness_check.h` supplies the assertion macro.
- The file depends on `-mlasx` for instruction availability and on `-fno-strict-aliasing` because of the pointer-based initialization style.

## Integration Points
- This source is part of GCC's LoongArch LASX regression coverage for immediate-form comparison intrinsics.
- It complements the register-register `xvmin_*` tests and the signed immediate max tests, exercising a different builtin expansion path where one operand is a compile-time constant.
- By covering multiple widths, it probes that immediate handling is consistent across vector modes.

## Risks
- Immediate constraints are implicit rather than documented in the source, so it is not obvious to a maintainer which values are boundary cases versus arbitrary samples.
- The file's packed constants require manual decoding to understand why a particular lane should remain unchanged or be replaced by the immediate.
- The test does not validate the exact generated instruction sequence, only the final functional result.

## Test/Build Signals
- Runtime success indicates correct signed minimum-with-immediate behavior across all covered widths.
- `ASSERTEQ_64` line-numbered failures identify the broken case directly.
- Compile-time failure would expose intrinsic availability issues, illegal immediate handling, or target flag regressions.
