# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/str_vnum_za_s.c

## Purpose
macro-driven ACLE assembly test for whole-ZA `str` builtins, especially the relation between tile number, vnum offsets, and address formation.

## Important APIs/Data Structures
- Macro surface: `TEST_STORE_ZA`.
- Key intrinsics/builtins: `vl`, `svstr_vnum_za`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `str_vnum_za_0_0`, `str_vnum_za_0_1`, `str_vnum_za_1_0`, `str_vnum_za_1_2`, and others.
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
