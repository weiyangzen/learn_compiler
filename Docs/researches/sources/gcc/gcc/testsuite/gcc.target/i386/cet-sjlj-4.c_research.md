# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-sjlj-4.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `raise0`, `__attribute__`, `main`
- Builtins/intrinsics touched: `__builtin_longjmp`, `__builtin_setjmp`
- Relevant attributes: `noinline, noclone`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `execute` before returning success or triggering a failure path.

## Dependencies
- Compiler options: `-O -fcf-protection`
- Target gating: `/* { dg-final { scan-assembler-times "endbr64" 3 { target { ! ia32 } } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_longjmp`, `__builtin_setjmp`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O -fcf-protection`
- Final checks: `/* { dg-final { scan-assembler-times "endbr32" 3 { target ia32 } } } */`; `/* { dg-final { scan-assembler-times "endbr64" 3 { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler-times "rdssp\[dq]" 2 } } */`; `/* { dg-final { scan-assembler-times "incssp\[dq]" 2 } } */`
