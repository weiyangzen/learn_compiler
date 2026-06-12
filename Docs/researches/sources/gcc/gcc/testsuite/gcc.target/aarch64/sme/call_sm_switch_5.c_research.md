# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/call_sm_switch_5.c

## Purpose
code-generation and ABI test for streaming-mode switches around calls and indirect calls.

## Important APIs/Data Structures
- Key intrinsics/builtins: `sve`, `svbool_t`, `vl`, `svcr`.
- Data structures: `struct callbacks`.
- Attribute surface: `streaming`, `streaming_compatible`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `n_caller`, `s_caller`, `sc_caller`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `stp`, `cntd`, `str`, `addvl`, `bl`, `smstart`, `smstop`, `ldr`, among others.

## Dependencies
- Includes: `arm_sve.h`.
- Target toggles: `#pragma GCC target "+sve"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.
- The testcase also leans on SVE or NEON type definitions to stress interactions between SME mode switching and other vector ABIs.

## Integration Points
- DejaGNU integration: `// { dg-final { check-function-bodies "**" "" } }`, `/* { dg-final { scan-assembler {n_caller:(?:(?!ret).)*\.cfi_offset 46, -16\n} } } */`, `/* { dg-final { scan-assembler {s_caller:(?:(?!ret).)*\.cfi_offset 46, -16\n} } } */`, `/* { dg-final { scan-assembler {sc_caller:(?:(?!ret).)*\.cfi_offset 46, -8\n} } } */`.
- External call surface: `ns_callee`, `s_callee`, `sc_callee`, `ns_ptr`, `s_ptr`, `sc_ptr`.
- Backend/runtime hooks under test: `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls -funwind-tables -fno-stack-clash-protection" }`.
- Assembly checks: 4 DejaGNU scan or body-check directive(s) validate the generated output.
