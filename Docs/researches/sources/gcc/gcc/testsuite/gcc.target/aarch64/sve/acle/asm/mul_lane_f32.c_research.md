# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_lane_f32.c

## Purpose
This file validates lane multiply for 32-bit floating-point SVE vectors. Its goal is to prove that the selected element of the second operand becomes the lane source in the final `fmul` instruction.

## Important APIs/Data Structures
The tested APIs are `svmul_lane_f32` and overloaded `svmul_lane`. The harness relies on `TEST_UNIFORM_Z`, `TEST_DUAL_Z`, and `TEST_DUAL_LANE_REG`. The main data type is `svfloat32_t`, with legal lane indexes `0` through `3`.

## Control Flow
The file covers tied and untied lane-0 cases, then individual tests for lanes `1`, `2`, and `3`. It also adds `z7` and `z8` source-register cases. As in the `f16` variant, the `z8` test expects GCC to preserve `d8`, move the value into an encodable low register, and then perform the lane multiply.

## Dependencies
`test_sve_acle.h` provides the macro scaffolding and ACLE declarations. Final validation uses the DejaGnu `check-function-bodies` rule embedded in the file.

## Integration Points
The file ties together intrinsic-level lane indexing, macro-generated wrapper functions, and AArch64 SVE lane-operand encoding rules. It also checks register allocation around a lane source that is not ideal for direct encoding.

## Risks
The main risk is lane mis-encoding, especially because the legal range is smaller than in the `f16` file. The high-register `z8` case is another pressure point because backend changes in spill policy or lane-source copying can break the expected sequence.

## Test/Build Signals
The pass signal is a clean `check-function-bodies` match across 8 functions. Expected patterns are `fmul` lane instructions plus a stack-preserving sequence for the `z8` register test.
