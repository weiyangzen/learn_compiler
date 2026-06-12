# Research: sources/gcc/gcc/testsuite/gcc.target/i386/falign-functions-3.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `falign-functions-3.c`.

## Important APIs/Data Structures
- Functions defined: `ALIGN`, `f32`
- Relevant attributes: `aligned (n`
- Preprocessor surface: `ALIGN`

## Control Flow
The translation unit defines multiple small helpers `ALIGN`, `f32`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O2 -falign-functions=32`
- Target gating: `/* { dg-final { scan-assembler ".align 4\n\t.globl\tf4" { target { ! *-*-darwin* } } } } */`; `/* { dg-final { scan-assembler ".align 64\n\t.globl\tf64" { target { ! *-*-darwin* } } } } */`
- Key macros/config: `ALIGN`

## Integration Points
- Post-build validation is wired through `scan-assembler` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -falign-functions=32`
- Final checks: `/* { dg-final { scan-assembler ".align 4\n\t.globl\tf4" { target { ! *-*-darwin* } } } } */`; `/* { dg-final { scan-assembler {.align 2,0x90\n\t.globl[ \t]_f4} { target *-*-darwin* } } } */`; `/* { dg-final { scan-assembler {.p2align 5\n\t.globl[ \t]_?f32} } } */`; `/* { dg-final { scan-assembler ".align 64\n\t.globl\tf64" { target { ! *-*-darwin* } } } } */`
