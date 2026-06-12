# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cf_check-7.c

## Purpose
This file validates `__cf_check__`-related control-flow protection behavior on x86. It focuses on how attributes and `-fcf-protection` options affect emitted `endbr` sequences and indirect-call checking.

## Important APIs/Data Structures
- Functions defined: `foo`
- Relevant attributes: `nocf_check`

## Control Flow
The file centers on a single function body, `foo`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-O2 -fcf-protection`
- Target gating: `/* { dg-do compile { target { "i?86-*-* x86_64-*-*" } } } */`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -fcf-protection`
- Final checks: `/* { dg-final { check-function-bodies "**" "" "" { target "*-*-*" } {^\t?\.} } } */`
