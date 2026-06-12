# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dot_lane_s32.c

## Purpose
This file validates `svdot_lane_s32` and overloaded `svdot_lane` lowering for signed 8-bit lane sources accumulated into 32-bit results. It specifically tests lane-immediate selection, destination or source aliasing, and special handling for lane-source registers such as `z8` and `z16`.

## Important APIs/Data Structures
The core types are `svint32_t` for the accumulator or result and `svint8_t` for the multiplicand and lane-source vectors. The file uses `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, and `TEST_DUAL_LANE_REG` to compare typed versus overloaded forms while stressing tied and special-register layouts.

## Control Flow
The early tests cover lane `0` with several alias patterns: tied accumulator, tied first source, tied lane source, and fully untied. The next functions verify lane immediates `1`, `2`, and `3` directly. The file ends with explicit `z8` and `z16` lane-source cases; `z8` is notable because the expected assembly saves and restores it around the operation, whereas `z16` can be used directly.

## Dependencies
The only include is `test_sve_acle.h`, and validation is driven by `check-function-bodies`. No extra feature flags are needed beyond the standard SVE setup for the testsuite.

## Integration Points
This file exercises lane-immediate encoding, dot-product instruction selection (`sdot`), overload resolution, register tying, and backend rules for using particular architectural vector registers as indexed lane sources.

## Risks
Lane operations are vulnerable to subtle regressions: the backend can choose the wrong lane index, mishandle accumulator or source aliasing, or forget the save and restore discipline needed for a special register like `z8`. Because the test matches exact sequences, even a small change in special-register handling is immediately visible.

## Test/Build Signals
The build signal is again the final body check. This file is especially diagnostic because each function isolates one lane or register-layout variant, making failures easy to map back to a specific code-generation rule.

