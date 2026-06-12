# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cmpccxadd-1.c

## Purpose
This file checks lowering of the CMPCCXADD intrinsics on x86-64. It verifies that each condition-code selector drives the expected instruction mnemonic family in generated assembly.

## Important APIs/Data Structures
- Functions defined: `cmpccxadd_test`
- Builtins/intrinsics touched: `_cmpccxadd_epi32`, `_cmpccxadd_epi64`
- Included files: `x86gprintrin.h`

## Control Flow
The file centers on a single function body, `cmpccxadd_test`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Headers/templates: `x86gprintrin.h`
- Compiler options: `-O2 -mcmpccxadd`
- Target gating: `/* { dg-do compile { target { ! ia32 } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `_cmpccxadd_epi32`, `_cmpccxadd_epi64`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mcmpccxadd`
- Final checks: `/* { dg-final { scan-assembler-times "cmpoxadd\[ \\t\]" 2 } } */`; `/* { dg-final { scan-assembler-times "cmpnoxadd\[ \\t\]" 2 } } */`; `/* { dg-final { scan-assembler-times "cmpbxadd\[ \\t\]" 2 } } */`; `/* { dg-final { scan-assembler-times "cmpnbxadd\[ \\t\]" 2 } } */`
