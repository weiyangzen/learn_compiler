# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_s8_x4.c

## Purpose
This file validates signed 8-bit 4-register non-temporal tuple loads for SVE2.1. It ensures that `svldnt1_s8_x4` and `svldnt1_x4` become a legal `ldnt1b` tuple load over four destination registers.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the per-case generator and validator.
- The tuple and element types are `svint8x4_t` and `int8_t`.
- The exercised APIs are `svldnt1_s8_x4`, `svldnt1_x4`, `svldnt1_vnum_s8_x4`, and `svldnt1_vnum_x4`.
- The test data includes tuple groups, `svcntb()`-scaled offsets, predicates, and runtime tuple-number arithmetic.

## Control Flow
After target setup, the file enumerates base, indexed, positive-offset, negative-offset, destination-group, predicate-remap, and `vnum` cases. The x4-specific coverage extends to large tuple-number constants and the runtime `x1` form.

## Dependencies
It depends on `test_sve_acle.h`, GCC SVE2.1 target support, and DejaGnu's `check-function-bodies`. There are no other direct code dependencies in the file.

## Integration Points
This file validates that the signed 8-bit tuple intrinsics use the same backend tuple-load path as the rest of the family while selecting `ldnt1b`. It also checks that a legal 4-register destination group survives backend allocation.

## Risks
Four-register tuple allocation and large-offset lowering make this file more brittle than the x2 form. Cases such as `z17`, `z22`, `m36`, and `vnum_x1` are the most sensitive to backend code-shape changes.

## Test/Build Signals
The file assembles on `aarch64_asm_sve2p1_ok` targets and otherwise compiles only. Passing means the final non-ILP32 body checker matches every expected `ldnt1b` tuple-load pattern.
