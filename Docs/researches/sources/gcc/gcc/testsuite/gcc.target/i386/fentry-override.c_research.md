# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fentry-override.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `fentry-override.c`.

## Important APIs/Data Structures
- Functions defined: `__attribute__`
- Relevant attributes: `no_instrument_function`

## Control Flow
The file centers on a single function body, `__attribute__`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-mfentry`
- Target gating: `/* { dg-do compile { target { *-*-linux* && { ! ia32 } } } } */`; `/* { dg-require-effective-target mfentry } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-not` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-mfentry`
- Effective-target requirements: `/* { dg-require-effective-target mfentry } */`
- Final checks: `/* { dg-final { scan-assembler-not "__fentry__" } } */`
