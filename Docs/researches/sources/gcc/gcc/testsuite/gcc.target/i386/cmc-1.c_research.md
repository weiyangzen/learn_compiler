# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cmc-1.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `cmc-1.c`.

## Important APIs/Data Structures
- Functions defined: `foo_xor`, `foo_sub`, `foo_eqz`
- Builtins/intrinsics touched: `__builtin_ia32_addcarryx_u32`

## Control Flow
The translation unit defines multiple small helpers `foo_xor`, `foo_sub`, `foo_eqz`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O2`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_ia32_addcarryx_u32`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2`
- Final checks: `/* { dg-final { scan-assembler "cmc" } } */`
