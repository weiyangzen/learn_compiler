# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-sjlj-6a.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `raise0`, `execute`
- Builtins/intrinsics touched: `__builtin_longjmp`, `__builtin_setjmp`

## Control Flow
The translation unit defines multiple small helpers `raise0`, `execute`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O -maddress-mode=short -fcf-protection -mx32`
- Target gating: `/* { dg-do compile { target { ! ia32 } } } */`; `/* { dg-require-effective-target maybe_x32 } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_longjmp`, `__builtin_setjmp`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O -maddress-mode=short -fcf-protection -mx32`
- Effective-target requirements: `/* { dg-require-effective-target maybe_x32 } */`
- Final checks: `/* { dg-final { scan-assembler-times "endbr64" 2 } } */`; `/* { dg-final { scan-assembler-times "movq\t\[^\n\]*(?:8\\+buf|buf\\+8)" 1 } } */`; `/* { dg-final { scan-assembler-times "subq\t(?:8\\+buf|buf\\+8)" 1 } } */`; `/* { dg-final { scan-assembler-times "shrl\t\\\$3," 1 } } */`
