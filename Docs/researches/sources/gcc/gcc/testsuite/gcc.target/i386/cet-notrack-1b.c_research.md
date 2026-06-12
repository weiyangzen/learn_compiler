# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-notrack-1b.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `foo`, `__attribute__`
- Relevant attributes: `nocf_check`

## Control Flow
The translation unit defines multiple small helpers `foo`, `__attribute__`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O -fcf-protection`
- Target gating: `/* { dg-final { scan-assembler-times "endbr64" 1 { target { ! ia32 } } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O -fcf-protection`
- Final checks: `/* { dg-final { scan-assembler-times "endbr32" 1 { target ia32 } } } */`; `/* { dg-final { scan-assembler-times "endbr64" 1 { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler-times "notrack call\[ \t]+" 2 } } */`
