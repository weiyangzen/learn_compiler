# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/zero_za.c

## Purpose
minimal ACLE assembly test for whole-ZA zeroing via `svzero_za`.

## Important APIs/Data Structures
- Macro surface: `PROTO`.
- Key intrinsics/builtins: `void`, `svzero_za`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `zero_za`.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `zero`, `ret`.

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
