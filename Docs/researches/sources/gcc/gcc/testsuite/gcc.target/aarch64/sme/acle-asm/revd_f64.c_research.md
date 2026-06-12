# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/revd_f64.c

## Purpose
macro-driven ACLE assembly test for `svrevd*` intrinsics, covering tied and untied register cases and masked variants.

## Important APIs/Data Structures
- Macro surface: `TEST_UNIFORM_Z`.
- Key intrinsics/builtins: `svfloat64_t`, `svrevd_f64_m`, `svrevd_m`, `svrevd_f64_z`, `svrevd_z`, `vdz`, `svrevd_f64_x`, `svrevd_x`.

## Control Flow
- The file is organized as a sequence of independent micro-tests such as `revd_f64_m_tied12`, `revd_f64_m_tied1`, `revd_f64_m_tied2`, `revd_f64_m_untied`, and others.
- The expected path is largely linear, with DejaGNU comments asserting that lowering introduces instructions such as `revd`, `ret`.

## Dependencies
- Includes: `test_sme_acle.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- DejaGNU integration: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.

## Risks
- Assembler regexes are brittle by design: instruction selection, prologue shape, or register allocation changes can require testcase updates.

## Test/Build Signals
- Assembly checks: 1 DejaGNU scan or body-check directive(s) validate the generated output.
