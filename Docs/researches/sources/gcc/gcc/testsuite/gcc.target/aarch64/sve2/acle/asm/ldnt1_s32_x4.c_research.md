# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_s32_x4.c

## Purpose
This file checks the signed 32-bit 4-register tuple-load variant of `ldnt1`. It ensures that `svldnt1_s32_x4` and `svldnt1_x4` generate `ldnt1w` over the correct tuple register group and with valid displacement lowering.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the shared generator for the function-level checks.
- The principal types are `svint32x4_t` and `int32_t`.
- The intrinsics under test are `svldnt1_s32_x4`, `svldnt1_x4`, `svldnt1_vnum_s32_x4`, and `svldnt1_vnum_x4`.
- The test data includes tuple groups, predicates, `svcntw()` VL counts, and runtime `x1` tuple numbers.

## Control Flow
After feature setup, the file enumerates macro-generated cases. It covers base and indexed loads, positive offsets up to `32 * svcntw()`, negative offsets down to `-36 * svcntw()`, tuple destination edge cases, low-predicate remapping, and both constant and variable `vnum` addressing.

## Dependencies
The file depends on `test_sve_acle.h`, GCC's SVE2.1 target support, and DejaGnu body matching. It has no runtime execution path and no dependencies outside the local test harness.

## Integration Points
Its integration role is to verify the full path from ACLE signed 32-bit tuple intrinsics to backend `ldnt1w` tuple loads, while also checking that legal 4-register allocation is preserved. The overloaded and typed APIs are intentionally validated side by side.

## Risks
This x4 file is especially exposed to backend changes in register grouping and large-offset formation. Cases using `z17`, `z22`, `m36`, or the dynamic `vnum_x1` path are the likely breakpoints for code-shape changes.

## Test/Build Signals
The directives request assembly on `aarch64_asm_sve2p1_ok` targets and compile-only fallback otherwise. Success is a passing non-ILP32 `check-function-bodies` run for every expected `ldnt1w` tuple-load body.
