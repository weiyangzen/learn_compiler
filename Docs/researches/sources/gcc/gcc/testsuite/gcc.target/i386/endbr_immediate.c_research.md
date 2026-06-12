# Research: sources/gcc/gcc/testsuite/gcc.target/i386/endbr_immediate.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `endbr_immediate.c`.

## Important APIs/Data Structures
- Functions defined: `foo`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`, `foo9`, `foo10`
- Preprocessor surface: `ENDBR_IMMEDIATE`, `EXTEND_ENDBR_IMMEDIATE`

## Control Flow
The translation unit defines multiple small helpers `foo`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`, `foo7`, `foo8`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-fcf-protection -O2`
- Target gating: `/* { dg-final { scan-assembler-not "$-81915917" { target { ia32 } } } } */`; `/* { dg-final { scan-assembler-not "$-98693133" { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler-not "$-423883778574778368" { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler "\[ \t\]*-81915917" { target { ia32 } } } } */`
- Key macros/config: `ENDBR_IMMEDIATE`, `EXTEND_ENDBR_IMMEDIATE`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-not`, `scan-assembler` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-fcf-protection -O2`
- Final checks: `/* { dg-final { scan-assembler-not "$-81915917" { target { ia32 } } } } */`; `/* { dg-final { scan-assembler-not "$-98693133" { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler-not "$-423883778574778368" { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler "\[ \t\]*-81915917" { target { ia32 } } } } */`
