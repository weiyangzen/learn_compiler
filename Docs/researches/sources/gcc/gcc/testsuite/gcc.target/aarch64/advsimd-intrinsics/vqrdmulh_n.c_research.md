# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrdmulh_n.c

## Purpose
Tests the scalar-immediate-style `vqrdmulh_n*` intrinsics, where a vector is multiplied by a scalar lane value supplied as a C argument. It verifies nominal behavior, true saturation, and the rounding-to-limit case for signed 16-bit and 32-bit vector forms.

## Important APIs/data structures
- `expected`, `expected_mul`, and `expected_round` are the golden result tables for the three execution modes.
- `TEST_VQRDMULH_N*` wraps `vqrdmulh_n_s16`, `vqrdmulh_n_s32`, `vqrdmulhq_n_s16`, and `vqrdmulhq_n_s32`.
- `Set_Neon_Cumulative_Sat`, `VLOAD`, `VDUP`, and `CHECK` come from the shared Neon harness.

## Control flow
1. `exec_vqrdmulh_n` declares signed source and destination vectors, clears output buffers, and loads baseline vector inputs from the harness `buffer`.
2. It runs all `_n` forms with arbitrary scalar multipliers and checks `expected`.
3. It overwrites the vector inputs with minimum signed values and reruns with minimum signed scalar multipliers to force saturation, then checks `expected_mul`.
4. It reruns with `0x8001`/`0x80000001` scalars to verify the rounding edge case and checks `expected_round`.
5. `main` calls `exec_vqrdmulh_n`.

## Dependencies
- `<arm_neon.h>` for the `_n` intrinsic interfaces.
- `arm-neon-ref.h` and `compute-ref-data.h` for vector declarations, shared input buffers, result storage, and checking helpers.

## Integration points
- Complements `vqrdmulh.c` and `vqrdmulh_lane.c` by covering the scalar-argument overload family.
- Depends on the testsuite’s shared cumulative-saturation helper to validate side effects across all overloads.

## Risks
- Scalar constants are chosen manually and are not generated from a mathematical reference routine, so maintenance requires care if the harness input data changes.
- Only signed 16-bit and 32-bit `_n` forms are covered.
- The file cannot distinguish a broken intrinsic from a broken saturation-helper implementation if both fail consistently.

## Test/build signals
- There are no explicit `dg-*` controls in this source.
- A successful run means the exact expected vectors are produced in the normal, saturating, and rounding-only phases for both 64-bit and 128-bit vector widths.
