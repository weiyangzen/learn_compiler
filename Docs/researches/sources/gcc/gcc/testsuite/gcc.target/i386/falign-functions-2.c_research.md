# Research: sources/gcc/gcc/testsuite/gcc.target/i386/falign-functions-2.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `falign-functions-2.c`.

## Important APIs/Data Structures
- Functions defined: `a`, `b`, `__attribute__`, `d`
- Relevant attributes: `optimize("-falign-functions=88:88:32"`

## Control Flow
The translation unit defines multiple small helpers `a`, `b`, `__attribute__`, `d`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O2 -falign-functions=64:8`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -falign-functions=64:8`
- Final checks: `/* { dg-final { scan-assembler-times ".p2align 6,,7" 2 } } */`; `/* { dg-final { scan-assembler-times ".p2align 7,,99" 1 } } */`; `/* { dg-final { scan-assembler-times ".p2align 7,,87" 1 } } */`; `/* { dg-final { scan-assembler-times ".p2align 5" 1 } } */`
