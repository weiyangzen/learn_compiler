# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/write_ver_za64.c

## Purpose
macro-driven ACLE assembly test that verifies vertical ZA write intrinsics lower to the expected `mova` stores across lane and tile variants.

## Important APIs/Data Structures
- Macro surface: `TEST_WRITE_ZA`.
- Key intrinsics/builtins: `svint64_t`, `svwrite_ver_za64_s64_m`, `svwrite_ver_za64_m`, `svuint64_t`, `svwrite_ver_za64_u64_m`, `svfloat64_t`, `svwrite_ver_za64_f64_m`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `write_za64_s64_0_0_z0`, `write_za64_s64_0_1_z0`, `write_za64_s64_0_w0_z0`, `write_za64_s64_0_w0p1_z0`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `mova`, `ret`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
