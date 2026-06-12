# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-sjlj-5.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `__attribute__`, `main`
- Relevant attributes: `noinline, noclone`
- Included files: `stdio.h`, `setjmp.h`

## Control Flow
The file exposes a normal test-driver flow rooted at `main`, which sequences helper calls `foo` before returning success or triggering a failure path.

## Dependencies
- Headers/templates: `stdio.h`, `setjmp.h`
- Compiler options: `-O -fcf-protection`
- Target gating: `/* { dg-final { scan-assembler-times "endbr64" 2 { target { ! ia32 } } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O -fcf-protection`
- Final checks: `/* { dg-final { scan-assembler-times "endbr32" 2 { target ia32 } } } */`; `/* { dg-final { scan-assembler-times "endbr64" 2 { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler-times "call	_?setjmp" 1 } } */`; `/* { dg-final { scan-assembler-times "call	_?longjmp" 1 } } */`
