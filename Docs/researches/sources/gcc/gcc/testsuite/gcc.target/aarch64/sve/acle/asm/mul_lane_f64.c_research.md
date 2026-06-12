# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/mul_lane_f64.c

## Purpose
This file tests 64-bit floating-point lane multiply for SVE. It ensures that `svmul_lane_f64` and overloaded `svmul_lane` calls lower to `fmul` using the correct `d`-lane source.

## Important APIs/Data Structures
The core APIs are `svmul_lane_f64` and `svmul_lane`, exercised through `TEST_UNIFORM_Z`, `TEST_DUAL_Z`, and `TEST_DUAL_LANE_REG`. The main vector type is `svfloat64_t`, and only lane indexes `0` and `1` are legal.

## Control Flow
The file checks tied and untied lane-0 cases, a lane-1 case, and then three register-allocation probes: `z7`, `z15`, and `z16`. The `z15` case expects a save/restore around `d15`, while the `z16` case checks that GCC copies the source into an encodable low register before issuing the lane multiply.

## Dependencies
The file includes `test_sve_acle.h` and uses the standard DejaGnu `check-function-bodies` footer for assembly verification.

## Integration Points
It bridges ACLE lane-selection intrinsics with backend encoding constraints for 64-bit lane operands. The late tests specifically integrate lane selection with the register allocator’s handling of borderline and out-of-range source registers.

## Risks
Because only two lane indexes exist, missing one would leave a large semantic hole. The `z15` and `z16` cases are also fragile indicators of register-allocator policy; a change in preservation or copy strategy can fail the regex even if the numerical operation remains correct.

## Test/Build Signals
The build signal is successful regex matching for 7 generated functions. Expected instructions include `fmul` lane forms, stack save/restore for `d15`, and register-copy setup for `z16`.
