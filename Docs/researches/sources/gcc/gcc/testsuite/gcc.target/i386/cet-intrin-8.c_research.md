# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-intrin-8.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `f1`, `f2`
- Builtins/intrinsics touched: `_wrussd`, `_wrussq`
- Included files: `immintrin.h`

## Control Flow
The translation unit defines multiple small helpers `f1`, `f2`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Headers/templates: `immintrin.h`
- Compiler options: `-O2 -mshstk`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `_wrussd`, `_wrussq`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mshstk`
- Final checks: `/* { dg-final { scan-assembler-times "wrussd" 1 { target ia32 } } } */`; `/* { dg-final { scan-assembler-times "wruss\[d|q]" 2 { target lp64 } } } */`
