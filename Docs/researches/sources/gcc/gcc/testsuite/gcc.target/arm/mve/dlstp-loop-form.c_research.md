# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/dlstp-loop-form.c

## Purpose
This file exercises GCC's Arm MVE DLSTP/LETP tail-predication lowering for a specific loop shape, either proving a transform is emitted or documenting loop forms that must be rejected.

## Important APIs/data structures
Important program-facing pieces are intrinsic calls: `__builtin_mve_vctp16qv8bi`, `vfmsq_m`, `vctp32q`, `vstrbq_p_s32`; vector/predicate types: `float16x8_t`, `mve_pred16_t`, `int32x4_t`; named functions: `c`, `n`, `g2`.

## Control flow
The file is organized around `c`, `n`, `g2`. Its interesting execution paths come from `while` loops, `for` loops, with predicates, vector loads/stores, or scalar helpers arranged so the compiler has one precise lowering case to optimize or diagnose.

## Dependencies
Visible source dependencies are none. Effective-target guards require arm_v8_1m_mve_fp_ok, and compile options/additional options mention arm_v8_1m_mve_fp, -Ofast -std=c99.

## Integration points
Within the testsuite, it exercises ACLE entry points like `__builtin_mve_vctp16qv8bi`, `vfmsq_m`, `vctp32q`, `vstrbq_p_s32`.

## Risks
Key risks are that predicate-sensitive intrinsics are prone to regressions when tail predication or inactive-lane semantics change.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_fp_ok. Final verification uses none. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
