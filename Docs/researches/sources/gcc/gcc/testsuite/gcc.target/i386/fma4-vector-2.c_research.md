# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma4-vector-2.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses compile-time checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `foo`
- Key data structures: arrays `r[256]`, `x[256]`, `y[256]`, `z[256]`

## Control Flow
The file centers on a single function body, `foo`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-O2 -mfma4 -ftree-vectorize -mtune=generic -mno-fma`
- Target gating: `/* { dg-do compile { target { ! ia32 } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mfma4 -ftree-vectorize -mtune=generic -mno-fma`
- Final checks: `/* { dg-final { scan-assembler "vfmaddps" } } */`; `/* { dg-final { scan-assembler "vfmsubps" } } */`
