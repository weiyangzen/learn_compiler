# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/str_za_s.c

## Purpose
macro-driven ACLE assembly test for whole-ZA `str` builtins, especially the relation between tile number, vnum offsets, and address formation.

## Important APIs/Data Structures
- Macro surface: `TEST_STORE_ZA`.
- Key intrinsics/builtins: `vl`, `svstr_za`, `svcntsb`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `str_za_0`, `str_za_1`, `str_za_w0`, `str_za_w0_1_vnum`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `str`, `ret`, `incb`, `decb`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
