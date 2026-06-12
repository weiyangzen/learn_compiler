# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/locally_streaming_1.c

## Purpose
code-generation test for locally streaming entry/exit sequences and value marshalling.

## Important APIs/Data Structures
- Key intrinsics/builtins: `sve`, `void`, `svcr`, `__arm_tpidr2_save`, `vl`, `v0`, `v1`, `v2`, `v3`, `v4`, and related calls.
- Attribute surface: `streaming, arm::inout("za")`, `locally_streaming`, `streaming`, `streaming_compatible`, `locally_streaming, arm::new("za")`, `inout("za")`, `streaming_compatible, arm::inout("za")`, `__arm_tpidr2_save`, `aarch64_vector_pcs`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `n_ls`, `s_ls`, `sc_ls`, `n_ls_new_za`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `cntd`, `str`, `stp`, `smstart`, `smstop`, `ldp`, `ret`, `mrs`, among others.

## Dependencies
- Target toggles: `#pragma GCC target "+sve"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `// { dg-final { check-function-bodies "**" "" } }`.
- External call surface: `consume_za`, `new`, `inout`, `__attribute__`.
- Backend/runtime hooks under test: `__arm_tpidr2_save`, `consume_za`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fno-stack-clash-protection" }`.
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
