# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/dlstp-int64x2.c

## Purpose
This file exercises GCC's Arm MVE DLSTP/LETP tail-predication lowering for a specific loop shape, either proving a transform is emitted or documenting loop forms that must be rejected.

## Important APIs/data structures
Important program-facing pieces are intrinsic calls: `vctp64q`, `vldrdq_gather_offset_z_s64`, `vcreateq_u64`, `vstrdq_scatter_offset_p_s64`; vector/predicate types: `mve_pred16_t`, `int64x2_t`.

## Control flow
The file is organized around top-level declarations. Its interesting execution paths come from `while` loops, with predicates, vector loads/stores, or scalar helpers arranged so the compiler has one precise lowering case to optimize or diagnose.

## Dependencies
Visible source dependencies are <arm_mve.h>, <stdio.h>, <stdlib.h>, "../lob.h". Effective-target guards require arm_v8_1m_mve_ok, and compile options/additional options mention arm_v8_1m_mve, -O2 -save-temps.

## Integration points
Within the testsuite, the file includes sibling test code such as `../lob.h`; it exercises ACLE entry points like `vctp64q`, `vldrdq_gather_offset_z_s64`, `vcreateq_u64`, `vstrdq_scatter_offset_p_s64`; DejaGnu final checks assert { scan-assembler-times {\tdlstp.64} 1 }, { scan-assembler-times {\tletp} 1 }, { scan-assembler-not "\tvctp" }, { scan-assembler-not "\tvpst" }, and 1 more.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes; predicate-sensitive intrinsics are prone to regressions when tail predication or inactive-lane semantics change.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_ok. Final verification uses { scan-assembler-times {\tdlstp.64} 1 }, { scan-assembler-times {\tletp} 1 }, { scan-assembler-not "\tvctp" }, { scan-assembler-not "\tvpst" }, { scan-assembler-not "p0" }. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
