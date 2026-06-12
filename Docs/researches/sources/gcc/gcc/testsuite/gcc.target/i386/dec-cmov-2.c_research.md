# Research: sources/gcc/gcc/testsuite/gcc.target/i386/dec-cmov-2.c

## Purpose
This file is a conditional-move code-generation test. It keeps GCC's branch-vs-`cmov` heuristics or pattern matching stable for the specific arithmetic/control pattern in the file.

## Important APIs/Data Structures
- Functions defined: `foo`, `bar`, `fool`, `barl`, `foos`, `bars`

## Control Flow
The translation unit defines multiple small helpers `foo`, `bar`, `fool`, `barl`, `foos`, `bars`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O2`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-not` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2`
- Final checks: `/* { dg-final { scan-assembler-not "lea(l|q)" } } */`; `/* { dg-final { scan-assembler-not "test(l|q|w)" } } */`
