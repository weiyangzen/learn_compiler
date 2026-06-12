# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/mve_immediates_1_n.c

## Purpose
This compile-only test validates that GCC accepts and lowers vqshrnbq, vqshrntq, vqshrnbq_m, vqshrntq_m, and 4 more to the intended MVE instruction sequence.

## Important APIs/data structures
Important program-facing pieces are intrinsic calls: `vqshrnbq`, `vqshrntq`, `vqshrnbq_m`, `vqshrntq_m`, `vqshrunbq`, `vqshruntq`, `vqshrunbq_m`, `vqshruntq_m`; vector/predicate types: `uint8x16_t`, `int8x16_t`, `uint16x8_t`, `int16x8_t`, `uint32x4_t`, `int32x4_t`, `float16x8_t`, `float32x4_t`, and 1 more; named functions: `test`; macros: `MACRO_VCVT_NAME`, `MACRO_VCVT_NAME_P`, `VCVT_TEST`, `VQSHRN_TEST`, `VQSHRUN_TEST`.

## Control flow
The file is mostly declarative, centered on `test`. There is little dynamic control flow in source form; the important path is the compiler's parsing, overload selection, and final assembly/diagnostic checks.

## Dependencies
Visible source dependencies are "arm_mve.h". Effective-target guards require arm_v8_1m_mve_fp_ok, and compile options/additional options mention arm_v8_1m_mve_fp, -O2.

## Integration points
Within the testsuite, the file includes sibling test code such as `arm_mve.h`; it exercises ACLE entry points like `vqshrnbq`, `vqshrntq`, `vqshrnbq_m`, `vqshrntq_m`, `vqshrunbq`, and 3 more.

## Risks
Key risks are that the test is intentionally minimal, so adjacent overloads or nearby instruction forms can still regress without being covered here.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_fp_ok. Final verification uses none. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
