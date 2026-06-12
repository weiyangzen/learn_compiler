# Research: sources/gcc/gcc/testsuite/gcc.target/i386/iamcu/test_struct_returning.c

## Purpose
This IAMCU test case checks ABI behavior for `test_struct_returning`. Its local scenario is `This tests returning of structures.`, and it uses the support headers plus low-level wrappers to verify layout, argument passing, or return-value rules against the Intel MCU x86 ABI expectations.

## Important APIs/data structures
Locally defined routines: `I, check_eax, check_eax_edx, check_float_edx, check_eax_float, check_float_float, check_all, main`. Named structs, unions, or enums: `IntegerRegisters, S_`. Notable macros or defines: `D`. Included support comes from `"defines.h", "macros.h", "args.h"`.

## Control flow
Most IAMCU tests execute entirely from `main`, which either runs assertion macros directly or drives wrapper calls like `WRAP_CALL` or `WRAP_RET` so register snapshots can be checked after the ABI-sensitive call or return completes.

## Dependencies
Source-level dependencies: `"defines.h", "macros.h", "args.h"`. Externally provided symbols or callbacks: `abort, D`. Most IAMCU cases rely on `defines.h`, `macros.h`, `args.h`, and the assembly support objects to turn ABI expectations into concrete register or memory observations.

## Integration points
These files integrate as a tightly coupled IAMCU mini-suite: support headers define expectations, `asm-support.S` exposes observation points, and each C file covers one ABI rule.

## Risks
The IAMCU suite is ABI-fragile by design: register names, packing rules, structure classification, varargs behavior, and support-wrapper assumptions must all stay aligned. A change in either compiler lowering or the hand-written support layer can cause misleading failures.

## Test/build signals
This file carries no local `dg-*` directives; its build signal comes from being compiled or linked as part of the IAMCU sub-suite that exercises the support layer together with the C tests.
