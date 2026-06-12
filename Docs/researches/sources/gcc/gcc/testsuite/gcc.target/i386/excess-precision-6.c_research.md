# Research: sources/gcc/gcc/testsuite/gcc.target/i386/excess-precision-6.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `excess-precision-6.c`.

## Important APIs/Data Structures
- Functions defined: `test_builtins`
- Builtins/intrinsics touched: `__builtin_sqrtf`, `__builtin_sqrt`

## Control Flow
The file centers on a single function body, `test_builtins`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-mfpmath=387 -O2 -fno-math-errno -fexcess-precision=standard`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-not` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_sqrtf`, `__builtin_sqrt`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-mfpmath=387 -O2 -fno-math-errno -fexcess-precision=standard`
- Final checks: `/* { dg-final { scan-assembler-not "fsqrt" } } */`
