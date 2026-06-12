# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/sibcall_1.c

## Purpose
tail-call eligibility test under streaming and ZA-state contracts.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`.
- Attribute surface: `streaming_compatible`, `streaming`, `locally_streaming`, `noipa`.

## Control Flow
- The code is intentionally straight-line so the compiler pass under test, rather than C-level branching, dominates the observed behaviour.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- DejaGNU integration: `/* { dg-final { scan-assembler {\tb\tsc_callee} } } */`, `/* { dg-final { scan-assembler {\tbl\ts_callee} } } */`, `/* { dg-final { scan-assembler {\tbl\tn_callee} } } */`, `/* { dg-final { scan-assembler {\tb\tsc_ls_callee} } } */`, and additional scan rules.
- External call surface: `sc_callee`, `s_callee`, `n_callee`, `__attribute__`.
- Backend/runtime hooks under test: `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Compiler options: `/* { dg-options "-O2" } */`.
- Assembly checks: 5 DejaGNU scan or body-check directive(s) validate the generated output.
