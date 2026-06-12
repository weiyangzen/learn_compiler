# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/mve-vcmp.c

## Purpose
This file is a GCC testsuite case for the ARM MVE/Helium SIMD path. The leading comment frames it as: MVE has only 128-bit vectors, so we can vectorize only half of the. It is an assemble-only probe for mve vcmp, keeping the source small so backend acceptance and emitted syntax are the primary signals.

## Important APIs/data structures
Included headers or shared test bodies are `<stdint.h>`. Preprocessor coverage is driven by macros such as `FUNC`, `ALL_FUNCS`. Named globals, arrays, or local data anchors include `i`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 1 loop construct(s) to sweep tables, lanes, or vectors through the same primitive. Macro expansion is used to replicate the same shape across signedness, element widths, or lane variants without changing the backend contract

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_v8_1m_mve_ok`. Build-time tuning is supplied with `arm_v8_1m_mve`, `"-O3"`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It sits at the boundary between ACLE/NEON or MVE intrinsics, vectorizer decisions, and the ARM backend instruction selector.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `assemble`. `dg-add-options`: `arm_v8_1m_mve`. `dg-additional-options`: `"-O3"`. `dg-require-effective-target`: `arm_v8_1m_mve_ok`. `dg-final` checks: 8 directive(s), including `{ scan-assembler-times {\tvcmp.i[0-9]+\teq, q[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvcmp.i[0-9]+\tne, q[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvcmp.s[0-9]+\tlt, q[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvcmp.s[0-9]+\tle, q[0-9]+, q[0-9]+\n`.
