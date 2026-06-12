# Research: sources/gcc/gcc/testsuite/gcc.target/i386/builtin-unreachable.c

## Purpose
This file is an x86 builtin regression test. It validates that GCC recognizes or lowers the targeted builtin interfaces correctly under the harness mode declared by the file.

## Important APIs/Data Structures
- Functions defined: `h`
- Builtins/intrinsics touched: `__builtin_unreachable`

## Control Flow
The file centers on a single function body, `h`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-O2 -fomit-frame-pointer`
- Target gating: `/* { dg-require-effective-target ia32 } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-not` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_unreachable`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -fomit-frame-pointer`
- Effective-target requirements: `/* { dg-require-effective-target ia32 } */`
- Final checks: `/* { dg-final { scan-assembler-not "%e\[bs\]p" } } */`; `/* { dg-final { scan-assembler-not "\[\\t \]+j" } } */`
