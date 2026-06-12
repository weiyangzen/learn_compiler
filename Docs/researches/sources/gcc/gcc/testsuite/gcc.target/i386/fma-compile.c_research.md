# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma-compile.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses compile-time checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `check_mm_fmadd_pd`, `check_mm256_fmadd_pd`, `check_mm_fmadd_ps`, `check_mm256_fmadd_ps`, `check_mm_fmadd_sd`, `check_mm_fmadd_ss`, `check_mm_fmsub_pd`, `check_mm256_fmsub_pd`, `check_mm_fmsub_ps`, `check_mm256_fmsub_ps`
- Builtins/intrinsics touched: `_mm_fmadd_pd`, `_mm256_fmadd_pd`, `_mm_fmadd_ps`, `_mm256_fmadd_ps`, `_mm_fmadd_sd`, `_mm_fmadd_ss`, `_mm_fmsub_pd`, `_mm256_fmsub_pd`, `_mm_fmsub_ps`, `_mm256_fmsub_ps`
- Included files: `x86intrin.h`

## Control Flow
The translation unit defines multiple small helpers `check_mm_fmadd_pd`, `check_mm256_fmadd_pd`, `check_mm_fmadd_ps`, `check_mm256_fmadd_ps`, `check_mm_fmadd_sd`, `check_mm_fmadd_ss`, `check_mm_fmsub_pd`, `check_mm256_fmsub_pd`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Headers/templates: `x86intrin.h`
- Compiler options: `-O2 -mfma`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `_mm_fmadd_pd`, `_mm256_fmadd_pd`, `_mm_fmadd_ps`, `_mm256_fmadd_ps`, `_mm_fmadd_sd`, `_mm_fmadd_ss`, `_mm_fmsub_pd`, `_mm256_fmsub_pd`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mfma`
- Final checks: `/* { dg-final { scan-assembler-times "vfmadd\[^s\]..ps" 2 } } */`; `/* { dg-final { scan-assembler-times "vfmsub\[^s\]..ps" 2 } } */`; `/* { dg-final { scan-assembler-times "vfnmadd...ps" 2 } } */`; `/* { dg-final { scan-assembler-times "vfnmsub...ps" 2 } } */`
