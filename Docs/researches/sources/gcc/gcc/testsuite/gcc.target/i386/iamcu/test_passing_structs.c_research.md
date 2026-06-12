# Research: sources/gcc/gcc/testsuite/gcc.target/i386/iamcu/test_passing_structs.c

## Purpose
This IAMCU test case checks ABI behavior for `test_passing_structs`. Its local scenario is `This tests passing of structs.`, and it uses the support headers plus low-level wrappers to verify layout, argument passing, or return-value rules against the Intel MCU x86 ABI expectations.

## Important APIs/data structures
Locally defined routines: `check_struct_passing1, check_struct_passing2, check_struct_passing3, check_struct_passing4, check_struct_passing7, check_struct_passing8, check_struct_passing9, check_struct_passing10, check_struct_passing11, check_struct_passing12, and 1 more`. Named structs, unions, or enums: `IntegerRegisters, int_struct, long_struct, longlong2_struct, longlong3_struct, is, flex1_struct, flex2_struct, complex1_struct, complex1a_struct, and 3 more`. Included support comes from `"defines.h", "args.h", <complex.h>`.

## Control flow
Most IAMCU tests execute entirely from `main`, which either runs assertion macros directly or drives wrapper calls like `WRAP_CALL` or `WRAP_RET` so register snapshots can be checked after the ABI-sensitive call or return completes.

## Dependencies
Source-level dependencies: `"defines.h", "args.h", <complex.h>`. Externally provided symbols or callbacks: `assert, WRAP_CALL`. Most IAMCU cases rely on `defines.h`, `macros.h`, `args.h`, and the assembly support objects to turn ABI expectations into concrete register or memory observations.

## Integration points
These files integrate as a tightly coupled IAMCU mini-suite: support headers define expectations, `asm-support.S` exposes observation points, and each C file covers one ABI rule.

## Risks
The IAMCU suite is ABI-fragile by design: register names, packing rules, structure classification, varargs behavior, and support-wrapper assumptions must all stay aligned. A change in either compiler lowering or the hand-written support layer can cause misleading failures.

## Test/build signals
This file carries no local `dg-*` directives; its build signal comes from being compiled or linked as part of the IAMCU sub-suite that exercises the support layer together with the C tests.
