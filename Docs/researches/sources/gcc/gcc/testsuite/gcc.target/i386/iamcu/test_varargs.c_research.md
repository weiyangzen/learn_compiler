# Research: sources/gcc/gcc/testsuite/gcc.target/i386/iamcu/test_varargs.c

## Purpose
This IAMCU test case checks ABI behavior for `test_varargs`. Its local scenario is `Test variable number of arguments passed to functions.`, and it uses the support headers plus low-level wrappers to verify layout, argument passing, or return-value rules against the Intel MCU x86 ABI expectations.

## Important APIs/data structures
Locally defined routines: `noprintf, main`. Named structs, unions, or enums: `types, arg`. Notable macros or defines: `ARG_INT, ARG_DOUBLE, ARG_POINTER`. Attributes that steer backend behavior: `noinline`. Included support comes from `<stdarg.h>, "defines.h"`.

## Control flow
Execution enters `main`, which builds an expected argument table, then calls `noprintf` and the external `iamcu_noprintf` with mixed varargs so the format parser can validate promoted values and ordering.

## Dependencies
Source-level dependencies: `<stdarg.h>, "defines.h"`. Externally provided symbols or callbacks: `va_start, assert, abort, iamcu_noprintf`. Most IAMCU cases rely on `defines.h`, `macros.h`, `args.h`, and the assembly support objects to turn ABI expectations into concrete register or memory observations.

## Integration points
These files integrate as a tightly coupled IAMCU mini-suite: support headers define expectations, `asm-support.S` exposes observation points, and each C file covers one ABI rule.

## Risks
The IAMCU suite is ABI-fragile by design: register names, packing rules, structure classification, varargs behavior, and support-wrapper assumptions must all stay aligned. A change in either compiler lowering or the hand-written support layer can cause misleading failures.

## Test/build signals
This file carries no local `dg-*` directives; its build signal comes from being compiled or linked as part of the IAMCU sub-suite that exercises the support layer together with the C tests.
