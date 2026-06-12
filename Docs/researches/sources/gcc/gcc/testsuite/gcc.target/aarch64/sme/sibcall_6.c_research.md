# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/sibcall_6.c

## Purpose
tail-call eligibility test under streaming and ZA-state contracts.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`.
- Attribute surface: `inout("za")`, `new("za")`, `noipa`.

## Control Flow
- The code is intentionally straight-line so the compiler pass under test, rather than C-level branching, dominates the observed behaviour.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- DejaGNU integration: `/* { dg-final { scan-assembler {\tb\tshared_callee} } } */`, `/* { dg-final { scan-assembler {\tbl\tnew_callee} } } */`, `/* { dg-final { scan-assembler {\tbl\tnormal_callee} } } */`.
- External call surface: `shared_callee`, `new`, `normal_callee`, `inout`.
- Backend/runtime hooks under test: `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Compiler options: `/* { dg-options "-O2" } */`.
- Assembly checks: 3 DejaGNU scan or body-check directive(s) validate the generated output.
