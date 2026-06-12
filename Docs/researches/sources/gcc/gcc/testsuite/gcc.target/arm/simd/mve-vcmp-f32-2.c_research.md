# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/mve-vcmp-f32-2.c

## Purpose
This file is a GCC testsuite case for the ARM MVE/Helium SIMD path. It is an assemble-only probe for mve vcmp f32 variant 2, keeping the source small so backend acceptance and emitted syntax are the primary signals.

## Important APIs/data structures
Included headers or shared test bodies are `<stdint.h>`. Preprocessor coverage is driven by macros such as `NB`, `FUNC`. Named globals, arrays, or local data anchors include `i`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 1 loop construct(s) to sweep tables, lanes, or vectors through the same primitive. Macro expansion is used to replicate the same shape across signedness, element widths, or lane variants without changing the backend contract

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_v8_1m_mve_fp_ok`. Build-time tuning is supplied with `arm_v8_1m_mve_fp`, `"-O3 -funsafe-math-optimizations"`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It sits at the boundary between ACLE/NEON or MVE intrinsics, vectorizer decisions, and the ARM backend instruction selector.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `assemble`. `dg-add-options`: `arm_v8_1m_mve_fp`. `dg-additional-options`: `"-O3 -funsafe-math-optimizations"`. `dg-require-effective-target`: `arm_v8_1m_mve_fp_ok`. `dg-final` checks: 10 directive(s), including `{ scan-assembler-times {\tvcmp.f32\teq, q[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvcmp.f32\tne, q[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvcmp.f32\tlt, q[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvcmp.f32\tle, q[0-9]+, q[0-9]+\n`.
