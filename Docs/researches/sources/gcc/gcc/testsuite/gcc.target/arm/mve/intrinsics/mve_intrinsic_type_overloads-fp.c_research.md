# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/mve_intrinsic_type_overloads-fp.c

## Purpose
This compile-only test checks Arm MVE intrinsic lowering around vmulq, vst1q. The source comment focus is: Test a few different supported ways of passing a scalar int value. The intrinsic vmulq was chosen arbitrarily, but it is representative of all intrinsics that take a non-const scal.

## Important APIs/data structures
Important program-facing pieces are intrinsic calls: `vmulq`, `vst1q`; vector/predicate types: `float16x8_t`, `float32x4_t`; named functions: `test_scalars`, `foo11`, `foo12`, `foo13`.

## Control flow
The file is mostly declarative, centered on `test_scalars`, `foo11`, `foo12`, `foo13`. There is little dynamic control flow in source form; the important path is the compiler's parsing, overload selection, and final assembly/diagnostic checks.

## Dependencies
Visible source dependencies are "arm_mve.h". Effective-target guards require arm_v8_1m_mve_fp_ok, and compile options/additional options mention arm_v8_1m_mve_fp, -O2 -Wno-pedantic -Wno-long-long -Wno-incompatible-pointer-types, -O2 -Wno-pedantic -Wno-long-long -fpermissive.

## Integration points
Within the testsuite, the file includes sibling test code such as `arm_mve.h`; it exercises ACLE entry points like `vmulq`, `vst1q`; DejaGnu final checks assert { scan-assembler-not "__ARM_undef" }.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_fp_ok. Final verification uses { scan-assembler-not "__ARM_undef" }. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
