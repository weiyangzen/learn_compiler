# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma4-vector.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses compile-time checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `flt_mul_add`, `dbl_mul_add`, `flt_mul_sub`, `dbl_mul_sub`, `flt_neg_mul_add`, `dbl_neg_mul_add`, `main`
- Preprocessor surface: `SIZE`
- Key data structures: arrays `f[SIZE]`, `d[SIZE]`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `flt_mul_add`, `flt_mul_sub`, `flt_neg_mul_add`, `dbl_mul_add`, `dbl_mul_sub`, `dbl_neg_mul_add`, `exit` before returning success or triggering a failure path.

## Dependencies
- Compiler options: `-O2 -mfma4 -ftree-vectorize -mtune=generic -mno-fma`
- Target gating: `/* { dg-do compile { target { ! ia32 } } } */`
- Key macros/config: `SIZE`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mfma4 -ftree-vectorize -mtune=generic -mno-fma`
- Final checks: `/* { dg-final { scan-assembler "vfmaddps" } } */`; `/* { dg-final { scan-assembler "vfmaddpd" } } */`; `/* { dg-final { scan-assembler "vfmsubps" } } */`; `/* { dg-final { scan-assembler "vfmsubpd" } } */`
