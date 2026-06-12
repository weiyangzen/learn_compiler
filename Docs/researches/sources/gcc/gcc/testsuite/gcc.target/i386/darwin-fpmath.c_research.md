# Research: sources/gcc/gcc/testsuite/gcc.target/i386/darwin-fpmath.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `darwin-fpmath.c`.

## Important APIs/Data Structures
- Functions defined: `foo`

## Control Flow
The file centers on a single function body, `foo`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- No external headers are included here; the file mostly depends on GCC builtin recognition plus DejaGnu directives embedded in the source.

## Integration Points
- Post-build validation is wired through `scan-assembler` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Final checks: `/* { dg-final { scan-assembler "addsd" } } */`
