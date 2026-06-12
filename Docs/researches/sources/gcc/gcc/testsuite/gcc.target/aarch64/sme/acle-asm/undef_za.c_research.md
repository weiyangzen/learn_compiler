# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/undef_za.c

## Purpose
small ACLE assembly test that proves `svundef_za` is treated as state metadata rather than emitting code, while remaining compatible with later ZA stores.

## Important APIs/Data Structures
- Macro surface: `PROTO`.
- Key intrinsics/builtins: `void`, `svundef_za`, `svzero_za`, `vl`, `svstr_za`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `undef_za_1`, `undef_za_2`, `undef_za_3`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `ret`, `str`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.
- ZA-sharing annotations are easy to miscompile because correctness depends on invisible architectural state in addition to ordinary registers.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
