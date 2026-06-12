# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma3-builtin.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses compile-time checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `flt_mul_add`, `dbl_mul_add`, `flt_mul_sub`, `dbl_mul_sub`, `flt_neg_mul_add_1`, `dbl_neg_mul_add_1`, `flt_neg_mul_add_2`, `dbl_neg_mul_add_2`, `flt_neg_mul_sub`, `dbl_neg_mul_sub`
- Builtins/intrinsics touched: `__builtin_fmaf`, `__builtin_fma`

## Control Flow
The translation unit defines multiple small helpers `flt_mul_add`, `dbl_mul_add`, `flt_mul_sub`, `dbl_mul_sub`, `flt_neg_mul_add_1`, `dbl_neg_mul_add_1`, `flt_neg_mul_add_2`, `dbl_neg_mul_add_2`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O2 -mfma -mno-fma4`
- Target gating: `/* { dg-do compile { target { ! ia32 } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_fmaf`, `__builtin_fma`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mfma -mno-fma4`
- Final checks: `/* { dg-final { scan-assembler-times "vfmadd...ss" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmadd...sd" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmsub...ss" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmsub...sd" 1 } } */`
