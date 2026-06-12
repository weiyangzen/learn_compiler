# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_lane_f16.c

## Purpose
This file tests SVE lane multiply on 16-bit floating-point vectors. It verifies that `svmul_lane_f16` and the overloaded `svmul_lane` forms select the correct scalar lane from the second vector operand and lower to `fmul ... zN.h[index]`.

## Important APIs/Data Structures
The central APIs are `svmul_lane_f16` and `svmul_lane`. The harness uses `TEST_UNIFORM_Z`, `TEST_DUAL_Z`, and `TEST_DUAL_LANE_REG`. Important data structures are `svfloat16_t` vectors and lane indexes `0` through `7`.

## Control Flow
The file starts with tied and untied lane-0 cases, then walks every legal lane index from `1` to `7`. It finishes with special register-allocation probes using `z7` and `z8`. The `z8` case is notable because the expected regex includes a save/restore of `d8` and a move into a low register before the lane multiply, which checks backend handling of awkward register choices.

## Dependencies
The only direct include is `test_sve_acle.h`. Build validation uses the usual DejaGnu `check-function-bodies` directive attached in comments.

## Integration Points
This test connects ACLE lane-selection syntax with the exact AArch64 SVE lane operand encoding. It also exercises register allocation around lane sources that are easy to encode directly versus those that require shuffling or preserving call-saved state.

## Risks
Lane-index bugs are easy to hide if only the opcode is checked, so the file’s per-lane cases are important. The `z8` path is also fragile because a backend change in save/restore strategy or lane-source rematerialization can invalidate the regex while leaving the arithmetic intact.

## Test/Build Signals
The main signal is successful regex matching for 12 generated functions. Expected assembly includes `fmul` lane forms and, for the `z8` case, explicit stack save/restore around `d8`.
