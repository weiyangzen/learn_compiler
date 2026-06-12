# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-notrack-icf-1.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `__attribute__`, `fn4`
- Relevant attributes: `noinline`, `noinline, nocf_check`

## Control Flow
The translation unit defines multiple small helpers `__attribute__`, `fn4`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O2 -fcf-protection=none`
- Target gating: `/* { dg-final { scan-assembler "set\[ \t]+fn2,fn1" { target { ! *-*-darwin* } } } } */`; `/* { dg-final { scan-assembler "set\[ \t]+fn3,fn1" { target { ! *-*-darwin* } } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-not`, `scan-assembler` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -fcf-protection=none`
- Final checks: `/* { dg-final { scan-assembler-not "endbr" } } */`; `/* { dg-final { scan-assembler-not "fn3:" } } */`; `/* { dg-final { scan-assembler "set\[ \t]+fn2,fn1" { target { ! *-*-darwin* } } } } */`; `/* { dg-final { scan-assembler "set\[ \t]+fn3,fn1" { target { ! *-*-darwin* } } } } */`
