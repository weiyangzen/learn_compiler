# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/mve_fpu3.c

## Purpose
This compile-only test uses foo1 as minimal wrappers to pin down MVE code generation, overload resolution, or diagnostics.

## Important APIs/data structures
Important program-facing pieces are named functions: `foo1`.

## Control flow
The file is mostly declarative, centered on `foo1`. There is little dynamic control flow in source form; the important path is the compiler's parsing, overload selection, and final assembly/diagnostic checks.

## Dependencies
Visible source dependencies are none. Effective-target guards require arm_v8_1m_mve_ok, and compile options/additional options mention -march=armv8.1-m.main+mve -mfloat-abi=soft -mthumb -mfpu=auto --save-temps.

## Integration points
Within the testsuite, its wrappers are exposed through `foo1`; DejaGnu final checks assert { scan-assembler "\.fpu softvfp" }.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_ok. Final verification uses { scan-assembler "\.fpu softvfp" }. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
