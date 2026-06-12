# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/call_sm_switch_7.c

## Purpose
code-generation and ABI test for streaming-mode switches around calls and indirect calls.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `volatile`, `v0`, `svint8_t`, `svint8x4_t`, `vl`, `svbool_t`, `v1`, `v2`, `v3`, and related calls.
- Attribute surface: `streaming`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `test_d0`, `test_d0_vec`, `test_q0`, `test_q1`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `smstop`, `bl`, `fmov`, `smstart`, `umov`, `str`, `ldr`, `stp`, among others.

## Dependencies
- Includes: `arm_neon.h`, `arm_sve.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.
- The testcase also leans on SVE or NEON type definitions to stress interactions between SME mode switching and other vector ABIs.

## Integration Points
- DejaGNU integration: `// { dg-final { check-function-bodies "**" "" } }`.
- External call surface: `produce_d0`, `consume_d0`, `produce_d0_vec`, `consume_d0_vec`, `produce_q0`, `consume_q0`, `produce_q1`, `consume_q1`, plus other declarations.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- The test guards ABI transitions around streaming mode and ZA state, so regressions here can signal call-clobber, unwind, or state-restoration bugs.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls" }`.
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
