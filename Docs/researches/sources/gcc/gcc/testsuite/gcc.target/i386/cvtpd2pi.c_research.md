# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cvtpd2pi.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `cvtpd2pi.c`.

## Important APIs/Data Structures
- Functions defined: `test`
- Builtins/intrinsics touched: `__builtin_ia32_cvtpd2pi`, `__builtin_ia32_paddd`, `__builtin_ia32_cvttpd2pi`
- Relevant attributes: `vector_size(8`, `vector_size(16`, `packed`
- Key data structures: arrays `r[0]`; structs `__attribute__`, `s`

## Control Flow
The file centers on a single function body, `test`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-O2 -msse2`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-not` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_ia32_cvtpd2pi`, `__builtin_ia32_paddd`, `__builtin_ia32_cvttpd2pi`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -msse2`
- Final checks: `/* { dg-final { scan-assembler-not "cvtpd2pi\[ \t]\[^\n\r]*\\(" } } */`; `/* { dg-final { scan-assembler-not "cvttpd2pi\[ \t]\[^\n\r]*\\(" } } */`
