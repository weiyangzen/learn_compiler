# Research: sources/gcc/gcc/testsuite/gcc.target/i386/iamcu/args.h

## Purpose
This header is part of the IAMCU ABI test scaffold. It defines constants, assertions, register bookkeeping, or helper macros that the individual IAMCU source files use to validate calling convention details.

## Important APIs/data structures
Named structs, unions, or enums: `IntegerRegisters`. Notable macros or defines: `INCLUDED_ARGS_H, I0, I1, I2, WRAP_CALL, WRAP_RET, clear_int_hardware_registers, clear_non_sret_int_hardware_registers, check_int_arguments, check_char_arguments, check_short_arguments, check_long_arguments, and 6 more`.

## Control flow
There is effectively no standalone runtime in this file; the value comes from preprocessing or inclusion into another test harness.

## Dependencies
Externally provided symbols or callbacks: `snapshot, snapshot_ret, __volatile__, assert, iamcu_memset, callthis, ebp, sret_eax, volatile_var, iregbits, num_iregs`.

## Integration points
These files integrate as a tightly coupled IAMCU mini-suite: support headers define expectations, `asm-support.S` exposes observation points, and each C file covers one ABI rule.

## Risks
The IAMCU suite is ABI-fragile by design: register names, packing rules, structure classification, varargs behavior, and support-wrapper assumptions must all stay aligned. A change in either compiler lowering or the hand-written support layer can cause misleading failures.

## Test/build signals
This file carries no local `dg-*` directives; its build signal comes from being compiled or linked as part of the IAMCU sub-suite that exercises the support layer together with the C tests.
