# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_s64_x4.c

## Purpose
This file validates signed 64-bit 4-register non-temporal tuple loads for SVE2.1. It ensures that `svldnt1_s64_x4` and `svldnt1_x4` map to a valid `ldnt1d` tuple-load body across the tested offsets and tuple-number forms.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` is the common macro used to define and validate each test case.
- The key types are `svint64x4_t` and `int64_t`.
- The exercised APIs are `svldnt1_s64_x4`, `svldnt1_x4`, `svldnt1_vnum_s64_x4`, and `svldnt1_vnum_x4`.
- The file stresses 4-register tuple groups, `svcntd()`-scaled offsets, predicates, and runtime `x1` tuple-number arithmetic.

## Control Flow
After target setup, the file emits a linearly ordered set of case functions. Those functions cover base and indexed loads, positive offsets through `32 * svcntd()`, negative offsets through `-36 * svcntd()`, nontrivial destination groups, predicate remaps from low inputs, and the full `vnum` matrix including `x1`.

## Dependencies
The direct dependency is `test_sve_acle.h`. The file also relies on GCC SVE2.1 feature selection and DejaGnu body matching to provide the compile-time validation path.

## Integration Points
This file tests the same ACLE-to-backend path as the other tuple-load files, but with stricter pressure on register grouping because four consecutive destination registers are required. The overloaded APIs are checked against the typed APIs in the same functions.

## Risks
The x4 layout makes the file more sensitive to backend tuple-allocation decisions and large-offset legalization. The `z17`, `z22`, `m36`, and runtime `vnum_x1` cases are especially likely to fail if code shape changes.

## Test/Build Signals
Assembly is required on `aarch64_asm_sve2p1_ok` targets, with compile-only fallback elsewhere. Passing means every expected non-ILP32 `ldnt1d` tuple-load body is matched by `check-function-bodies`.
