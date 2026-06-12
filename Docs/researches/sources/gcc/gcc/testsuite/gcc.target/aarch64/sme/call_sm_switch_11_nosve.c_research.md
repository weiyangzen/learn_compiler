# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/call_sm_switch_11_nosve.c

## Purpose
code-generation and ABI test for streaming-mode switches around calls and indirect calls.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_get_current_vg`, `svcr`, `__arm_sme_state`.
- Data structures: `struct callbacks`.
- Attribute surface: `streaming`, `streaming_compatible`, `__arm_get_current_vg`, `__arm_sme_state`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `sc_caller_sme`, `sc_caller`, `sc_caller_x0`, `sc_caller_x1`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `cmp`, `csetm`, `stp`, `bl`, `str`, `mrs`, `ldr`, `tst`, among others.

## Dependencies
- Target toggles: `#pragma GCC target "+nosve"`, `#pragma GCC target "+nosme"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `// { dg-final { check-function-bodies "**" "" "" { target "*-*-*" } {\t\.inst} } }`, `/* { dg-final { scan-assembler {sc_caller_sme:(?:(?!ret).)*\.cfi_offset 46, -72\n} } } */`, `/* { dg-final { scan-assembler {sc_caller:(?:(?!ret).)*\.cfi_offset 46, -72\n} } } */`.
- External call surface: `ns_callee`, `s_callee`, `sc_callee`, `ns_callee_stack`.
- Backend/runtime hooks under test: `__arm_sme_state`, `__arm_get_current_vg`, `callee`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls -funwind-tables -mtrack-speculation" }`.
- Assembly checks: 3 DejaGNU scan or body-check directive(s) validate the generated output.
