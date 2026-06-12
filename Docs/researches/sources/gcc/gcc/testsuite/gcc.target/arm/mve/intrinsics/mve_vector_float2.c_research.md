# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/mve_vector_float2.c

## Purpose
This compile-only test uses foo32, foo16 as minimal wrappers to pin down MVE code generation, overload resolution, or diagnostics.

## Important APIs/data structures
Important program-facing pieces are vector/predicate types: `float32x4_t`, `float16x8_t`; named functions: `foo32`, `foo16`.

## Control flow
The file is mostly declarative, centered on `foo32`, `foo16`. There is little dynamic control flow in source form; the important path is the compiler's parsing, overload selection, and final assembly/diagnostic checks.

## Dependencies
Visible source dependencies are "arm_mve.h". Effective-target guards require arm_hard_ok, arm_v8_1m_mve_fp_ok, and compile options/additional options mention arm_v8_1m_mve_fp, -mfloat-abi=hard.

## Integration points
Within the testsuite, the file includes sibling test code such as `arm_mve.h`; its wrappers are exposed through `foo32`, `foo16`; DejaGnu final checks assert { scan-assembler-times "vmov\\tq\[0-7\], q\[0-7\]" 2 }, { scan-assembler-times "vstrw.32*" 1 }, { scan-assembler-times "vstrh.16*" 1 }, { scan-assembler-times "vldrw.32*" 1 }, and 2 more.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_hard_ok, arm_v8_1m_mve_fp_ok. Final verification uses { scan-assembler-times "vmov\\tq\[0-7\], q\[0-7\]" 2 }, { scan-assembler-times "vstrw.32*" 1 }, { scan-assembler-times "vstrh.16*" 1 }, { scan-assembler-times "vldrw.32*" 1 }, { scan-assembler-times "vldrh.16*" 1 }, and 1 more. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
