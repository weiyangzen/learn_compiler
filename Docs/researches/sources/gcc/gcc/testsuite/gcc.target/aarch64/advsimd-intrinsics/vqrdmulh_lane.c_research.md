# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrdmulh_lane.c

## Purpose
Validates the lane-based `vqrdmulh_lane*` and `vqrdmulhq_lane*` intrinsics. Unlike the plain vector form, this file checks that GCC selects one lane from a smaller second operand vector and applies the rounded saturating doubling multiply-high correctly.

## Important APIs/data structures
- `expected`, `expected_mul`, and `expected_round` encode normal results, forced multiply saturation, and rounding-to-limit behavior.
- `TEST_VQRDMULH_LANE*` expands to `vqrdmulh_lane_s16`, `vqrdmulh_lane_s32`, `vqrdmulhq_lane_s16`, and `vqrdmulhq_lane_s32`, with explicit lane indices.
- `vector2` is declared only in the narrow shapes needed by the lane intrinsics, reflecting the API contract that lane sources are smaller vectors.

## Control flow
1. `exec_vqrdmulh_lane` declares source vectors, result vectors, and the reduced-shape lane source vectors.
2. It loads baseline data from `buffer`, duplicates constant lane-source values, and invokes each lane form with fixed lane numbers chosen “arbitrarily.”
3. It checks ordinary behavior against `expected`.
4. It repeats with all-`0x8000`/`0x80000000` data to force multiplication saturation and checks `expected_mul`.
5. It repeats again with `0x8001`/`0x80000001` lane values to cover rounding without cumulative saturation and checks `expected_round`.
6. `main` calls `exec_vqrdmulh_lane`.

## Dependencies
- `<arm_neon.h>` for lane intrinsic declarations.
- `arm-neon-ref.h` and `compute-ref-data.h` for the testsuite data model, saturation reset helper, stores, and `CHECK` logic.

## Integration points
- Uses the same harness conventions as the other `vqrdmulh*` files, so regressions can be compared across plain, lane, and `_n` forms.
- Specifically exercises operand-shape differences that matter to GCC overload resolution and instruction selection.

## Risks
- Lane indices are fixed and sparse, so the file checks representative positions rather than exhaustive lane coverage.
- As with the plain form, the saturation-flag behavior is only observable through the shared test harness.
- The test assumes exact mapping between lane intrinsics and hardware semantics; a mismatch in the front-end builtin signatures would surface here.

## Test/build signals
- No explicit `dg-*` directives appear in the file.
- Passing requires exact matches for all four lane variants in the nominal, saturating, and rounding edge-case phases.
