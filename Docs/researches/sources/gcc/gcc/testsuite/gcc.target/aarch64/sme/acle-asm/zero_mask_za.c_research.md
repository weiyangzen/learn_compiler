# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/zero_mask_za.c

## Purpose
ACLE assembly test for masked ZA zeroing, enumerating representative masks to prove the compiler selects the right element groupings.

## Important APIs/Data Structures
- Macro surface: `PROTO`.
- Key intrinsics/builtins: `void`, `svzero_mask_za`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `zero_mask_za_0`, `zero_mask_za_01`, `zero_mask_za_80`, `zero_mask_za_03`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `zero`, `ret`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
