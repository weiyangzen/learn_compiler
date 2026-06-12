# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/mve_vldr_z.c

## Purpose
This compile-only test validates that GCC accepts and lowers vldrbq_z_s16, vmladavaq_p_s16, vstrbq_scatter_offset_s32, vldrbq_z_s32, and 2 more to the intended MVE instruction sequence.

## Important APIs/data structures
Important program-facing pieces are intrinsic calls: `vldrbq_z_s16`, `vmladavaq_p_s16`, `vstrbq_scatter_offset_s32`, `vldrbq_z_s32`, `vmladavaq_p_s32`, `vldrhq_z_s32`; vector/predicate types: `int32x4_t`, `uint32x4_t`, `mve_pred16_t`, `int16x8_t`; named functions: `foo`, `foo1`, `foo2`.

## Control flow
The file is organized around `foo`, `foo1`, `foo2`. Its interesting execution paths come from `for` loops, with predicates, vector loads/stores, or scalar helpers arranged so the compiler has one precise lowering case to optimize or diagnose.

## Dependencies
Visible source dependencies are "arm_mve.h". Effective-target guards require arm_v8_1m_mve_ok, and compile options/additional options mention arm_v8_1m_mve, -O2.

## Integration points
Within the testsuite, the file includes sibling test code such as `arm_mve.h`; it exercises ACLE entry points like `vldrbq_z_s16`, `vmladavaq_p_s16`, `vstrbq_scatter_offset_s32`, `vldrbq_z_s32`, `vmladavaq_p_s32`, and 1 more.

## Risks
Key risks are that the test is intentionally minimal, so adjacent overloads or nearby instruction forms can still regress without being covered here.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_ok. Final verification uses none. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
