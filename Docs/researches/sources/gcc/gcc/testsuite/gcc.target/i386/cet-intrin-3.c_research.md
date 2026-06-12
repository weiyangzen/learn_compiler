# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-intrin-3.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `f1`, `f3`, `f2`, `f4`
- Builtins/intrinsics touched: `_get_ssp`, `_inc_ssp`
- Included files: `immintrin.h`

## Control Flow
The translation unit defines multiple small helpers `f1`, `f3`, `f2`, `f4`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Headers/templates: `immintrin.h`
- Compiler options: `-O -fcf-protection -mshstk`
- Target gating: `/* { dg-final { scan-assembler-times "endbr64" 4 { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler "rdssp\[dq]\[ \t]+(%|)\[re]ax" { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler "incssp\[dq]\[ \t]+(%|)\[re]di" { target { ! ia32 } } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times`, `scan-assembler` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `_get_ssp`, `_inc_ssp`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O -fcf-protection -mshstk`
- Final checks: `/* { dg-final { scan-assembler-times "endbr32" 2 { target ia32 } } } */`; `/* { dg-final { scan-assembler-times "endbr64" 4 { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler "rdsspd|incsspd\[ \t]+(%|)eax" { target ia32 } } } */`; `/* { dg-final { scan-assembler "rdssp\[dq]\[ \t]+(%|)\[re]ax" { target { ! ia32 } } } } */`
