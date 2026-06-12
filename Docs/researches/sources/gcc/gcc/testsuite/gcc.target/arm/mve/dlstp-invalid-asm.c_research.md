# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/dlstp-invalid-asm.c

## Purpose
This file exercises GCC's Arm MVE DLSTP/LETP tail-predication lowering for a specific loop shape, either proving a transform is emitted or documenting loop forms that must be rejected.

## Important APIs/data structures
Important program-facing pieces are intrinsic calls: `vctp8q`, `vldrbq_z_u8`, `vaddq_x_u8`, `vstrbq_p_u8`, `vctp32q`, `vldrwq_z_s32`, `vstrwq_p_s32`, `vaddq_u8`, and 28 more; vector/predicate types: `mve_pred16_t`, `uint8x16_t`, `int32x4_t`, `uint16x8_t`, `int8x16_t`; named functions: `test0`, `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test9`, and 24 more.

## Control flow
The file is organized around `test0`, `test1`, `test2`, `test3`, `test4`, and 27 more. Its interesting execution paths come from `while` loops, `for` loops, with predicates, vector loads/stores, or scalar helpers arranged so the compiler has one precise lowering case to optimize or diagnose.

## Dependencies
Visible source dependencies are <limits.h>, <arm_mve.h>. Effective-target guards require arm_v8_1m_mve_ok, and compile options/additional options mention arm_v8_1m_mve, -O3 -save-temps.

## Integration points
Within the testsuite, it exercises ACLE entry points like `vctp8q`, `vldrbq_z_u8`, `vaddq_x_u8`, `vstrbq_p_u8`, `vctp32q`, and 31 more; DejaGnu final checks assert { scan-assembler-not "\tdlstp" }, { scan-assembler-not "\tletp" }.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes; predicate-sensitive intrinsics are prone to regressions when tail predication or inactive-lane semantics change.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_ok. Final verification uses { scan-assembler-not "\tdlstp" }, { scan-assembler-not "\tletp" }. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
