# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/mve_fp_fpu2.c

## Purpose
This compile-only test uses foo1 as minimal wrappers to pin down MVE code generation, overload resolution, or diagnostics.

## Important APIs/data structures
Important program-facing pieces are vector/predicate types: `int8x16_t`; named functions: `foo1`.

## Control flow
The file is mostly declarative, centered on `foo1`. There is little dynamic control flow in source form; the important path is the compiler's parsing, overload selection, and final assembly/diagnostic checks.

## Dependencies
Visible source dependencies are "arm_mve.h". Effective-target guards require arm_v8_1m_mve_fp_ok, arm_softfp_ok, and compile options/additional options mention arm_v8_1m_mve_fp, -mfloat-abi=softfp.

## Integration points
Within the testsuite, the file includes sibling test code such as `arm_mve.h`; its wrappers are exposed through `foo1`; DejaGnu final checks assert { scan-assembler "\.fpu fpv5(-sp|)-d16" }.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_fp_ok, arm_softfp_ok. Final verification uses { scan-assembler "\.fpu fpv5(-sp|)-d16" }. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
