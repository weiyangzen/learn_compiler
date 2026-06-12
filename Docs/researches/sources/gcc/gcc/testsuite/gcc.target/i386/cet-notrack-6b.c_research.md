# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-notrack-6b.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `func`
- Relevant attributes: `nocf_check`

## Control Flow
The file centers on a single function body, `func`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-fpermissive -O0 -fcf-protection`
- Target gating: `/* { dg-final { scan-assembler-times "endbr64" 1 { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler-not "\tcall\[ \t]+" { target { ! ia32 } || { ! *-*-darwin* } } } } */`; `/* { dg-final { scan-assembler-times "\tcall\[ \t]+" 1 { target { ia32 && *-*-darwin* } } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times`, `scan-assembler-not` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-fpermissive -O0 -fcf-protection`
- Final checks: `/* { dg-final { scan-assembler-times "endbr32" 1 { target ia32 } } } */`; `/* { dg-final { scan-assembler-times "endbr64" 1 { target { ! ia32 } } } } */`; `/* { dg-final { scan-assembler-not "\tcall\[ \t]+" { target { ! ia32 } || { ! *-*-darwin* } } } } */`; `/* { dg-final { scan-assembler-times "\tcall\[ \t]+" 1 { target { ia32 && *-*-darwin* } } } } */`
