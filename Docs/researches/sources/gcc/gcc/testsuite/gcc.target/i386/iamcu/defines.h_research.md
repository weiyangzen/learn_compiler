# Research: sources/gcc/gcc/testsuite/gcc.target/i386/iamcu/defines.h

## Purpose
This header is part of the IAMCU ABI test scaffold. It defines constants, assertions, register bookkeeping, or helper macros that the individual IAMCU source files use to validate calling convention details.

## Important APIs/data structures
Named structs, unions, or enums: `dummytype`. Notable macros or defines: `DEFINED_DEFINES_H, CHECK_LONG_DOUBLE, CHECK_FLOAT128, CHECK_COMPLEX, CHECK_LARGER_STRUCTS, CHECK_FLOAT_DOUBLE_PASSING, CHECK_LARGER_UNION_PASSING, CHECK_VARARGS, CHECK_LARGE_SCALAR_PASSING, TYPE_SIZE_CHAR, TYPE_SIZE_SHORT, TYPE_SIZE_INT, and 30 more`. Attributes that steer backend behavior: `__unused__, __packed__`.

## Control flow
There is effectively no standalone runtime in this file; the value comes from preprocessing or inclusion into another test harness.

## Dependencies
Externally provided symbols or callbacks: `abort`.

## Integration points
These files integrate as a tightly coupled IAMCU mini-suite: support headers define expectations, `asm-support.S` exposes observation points, and each C file covers one ABI rule.

## Risks
The IAMCU suite is ABI-fragile by design: register names, packing rules, structure classification, varargs behavior, and support-wrapper assumptions must all stay aligned. A change in either compiler lowering or the hand-written support layer can cause misleading failures.

## Test/build signals
This file carries no local `dg-*` directives; its build signal comes from being compiled or linked as part of the IAMCU sub-suite that exercises the support layer together with the C tests.
