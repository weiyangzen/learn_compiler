# Research: sources/gcc/gcc/testsuite/gcc.target/i386/iamcu/macros.h

## Purpose
This header is part of the IAMCU ABI test scaffold. It defines constants, assertions, register bookkeeping, or helper macros that the individual IAMCU source files use to validate calling convention details.

## Important APIs/data structures
Named structs, unions, or enums: `_str, _union, and, of, _uni`. Notable macros or defines: `check_size, check_align, check_align_lv, check_basic_struct_size_and_align, check_array_size_and_align, check_basic_union_size_and_align, run_signed_tests2, run_signed_tests3, check_struct_and_union3`.

## Control flow
There is effectively no standalone runtime in this file; the value comes from preprocessing or inclusion into another test harness.

## Dependencies
Externally provided symbols or callbacks: `check_size, check_align_lv, _function`.

## Integration points
These files integrate as a tightly coupled IAMCU mini-suite: support headers define expectations, `asm-support.S` exposes observation points, and each C file covers one ABI rule.

## Risks
The IAMCU suite is ABI-fragile by design: register names, packing rules, structure classification, varargs behavior, and support-wrapper assumptions must all stay aligned. A change in either compiler lowering or the hand-written support layer can cause misleading failures.

## Test/build signals
This file carries no local `dg-*` directives; its build signal comes from being compiled or linked as part of the IAMCU sub-suite that exercises the support layer together with the C tests.
