# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/mve-vneg.c

## Purpose
This file is a GCC testsuite case for the ARM MVE/Helium SIMD path. The leading comment frames it as: vmnvq supports only 16-bit and 32-bit elements.. It is an assemble-only probe for mve vneg, keeping the source small so backend acceptance and emitted syntax are the primary signals.

## Important APIs/data structures
Included headers or shared test bodies are `<stdint.h>`, `<arm_mve.h>`. Preprocessor coverage is driven by macros such as `FUNC`, `FUNC_FLOAT`. Named globals, arrays, or local data anchors include `i`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 2 loop construct(s) to sweep tables, lanes, or vectors through the same primitive. Macro expansion is used to replicate the same shape across signedness, element widths, or lane variants without changing the backend contract

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_v8_1m_mve_fp_ok`. Build-time tuning is supplied with `arm_v8_1m_mve_fp`, `"-O3"`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It sits at the boundary between ACLE/NEON or MVE intrinsics, vectorizer decisions, and the ARM backend instruction selector.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `assemble`. `dg-add-options`: `arm_v8_1m_mve_fp`. `dg-additional-options`: `"-O3"`. `dg-require-effective-target`: `arm_v8_1m_mve_fp_ok`. `dg-final` checks: 5 directive(s), including `{ scan-assembler-times {vneg.s[0-9]+\tq[0-9]+, q[0-9]+`; `{ scan-assembler-times {vneg.f[0-9]+\tq[0-9]+, q[0-9]+`; `{ scan-assembler-times {vldr[bhw].[0-9]+\tq[0-9]+`; `{ scan-assembler-times {vstr[bhw].[0-9]+\tq[0-9]+`.
