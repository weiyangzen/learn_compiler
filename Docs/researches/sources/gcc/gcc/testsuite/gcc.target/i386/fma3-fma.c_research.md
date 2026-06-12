# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma3-fma.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses compile-time checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `flt_mul_add`, `dbl_mul_add`, `flt_mul_sub`, `dbl_mul_sub`, `flt_neg_mul_add`, `dbl_neg_mul_add`, `flt_neg_mul_sub`, `dbl_neg_mul_sub`, `main`
- Key data structures: arrays `f[10]`, `d[10]`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `flt_mul_add`, `flt_mul_sub`, `flt_neg_mul_add`, `flt_neg_mul_sub`, `dbl_mul_add`, `dbl_mul_sub`, `dbl_neg_mul_add`, `dbl_neg_mul_sub` before returning success or triggering a failure path.

## Dependencies
- Compiler options: `-O2 -mfma -mno-fma4`
- Target gating: `/* { dg-do compile { target { ! ia32 } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mfma -mno-fma4`
- Final checks: `/* { dg-final { scan-assembler "vfmadd...ss" } } */`; `/* { dg-final { scan-assembler "vfmadd...sd" } } */`; `/* { dg-final { scan-assembler "vfmsub...ss" } } */`; `/* { dg-final { scan-assembler "vfmsub...sd" } } */`
