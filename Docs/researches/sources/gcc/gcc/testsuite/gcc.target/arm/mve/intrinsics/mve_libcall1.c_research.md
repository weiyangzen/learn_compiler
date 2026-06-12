# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/mve_libcall1.c

## Purpose
This compile-only test uses foo, foo1, foo2, foo3, and 4 more as minimal wrappers to pin down MVE code generation, overload resolution, or diagnostics.

## Important APIs/data structures
Important program-facing pieces are named functions: `foo`, `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`.

## Control flow
The file is mostly declarative, centered on `foo`, `foo1`, `foo2`, `foo3`, `foo4`, and 3 more. There is little dynamic control flow in source form; the important path is the compiler's parsing, overload selection, and final assembly/diagnostic checks.

## Dependencies
Visible source dependencies are none. Effective-target guards require arm_v8_1m_mve_ok, and compile options/additional options mention -march=armv8.1-m.main+mve -mfloat-abi=hard -mthumb -mfpu=auto -mno-long-calls --save-temps.

## Integration points
Within the testsuite, its wrappers are exposed through `foo`, `foo1`, `foo2`, `foo3`, `foo4`, and 3 more; DejaGnu final checks assert { scan-assembler-times "bl\\t__aeabi_fadd" 2 }, { scan-assembler-times "bl\\t__aeabi_fsub" 2 }, { scan-assembler-times "bl\\t__aeabi_fmul" 2 }, { scan-assembler "bl\\t__aeabi_fdiv" }, and 4 more.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_ok. Final verification uses { scan-assembler-times "bl\\t__aeabi_fadd" 2 }, { scan-assembler-times "bl\\t__aeabi_fsub" 2 }, { scan-assembler-times "bl\\t__aeabi_fmul" 2 }, { scan-assembler "bl\\t__aeabi_fdiv" }, { scan-assembler "bl\\t__aeabi_fcmplt" }, and 3 more. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
