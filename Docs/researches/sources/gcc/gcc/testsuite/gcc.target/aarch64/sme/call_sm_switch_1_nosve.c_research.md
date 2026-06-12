# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/call_sm_switch_1_nosve.c

## Purpose
code-generation and ABI test for streaming-mode switches around calls and indirect calls.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_get_current_vg`, `svcr`, `__arm_sme_state`.
- Data structures: `struct callbacks`.
- Attribute surface: `streaming`, `streaming_compatible`, `__arm_get_current_vg`, `__arm_sme_state`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `n_caller`, `s_caller`, `sc_caller_sme`, `sc_caller`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `stp`, `bl`, `str`, `smstart`, `smstop`, `ldr`, `blr`, `ldp`, among others.

## Dependencies
- Target toggles: `#pragma GCC target "+nosve"`, `#pragma GCC target "+nosme"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `// { dg-final { check-function-bodies "**" "" "" { target "*-*-*" } {\t\.inst} } }`, `/* { dg-final { scan-assembler {n_caller:(?:(?!ret).)*\.cfi_offset 46, -80\n} } } */`, `/* { dg-final { scan-assembler {s_caller:(?:(?!ret).)*\.cfi_offset 46, -80\n} } } */`, `/* { dg-final { scan-assembler {sc_caller_sme:(?:(?!ret).)*\.cfi_offset 46, -72\n} } } */`, and additional scan rules.
- External call surface: `ns_callee`, `s_callee`, `sc_callee`, `ns_callee_stack`, `ns_ptr`, `s_ptr`, `sc_ptr`.
- Backend/runtime hooks under test: `__arm_sme_state`, `__arm_get_current_vg`, `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls -funwind-tables" }`.
- Assembly checks: 5 DejaGNU scan or body-check directive(s) validate the generated output.
