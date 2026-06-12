# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/mve-vsub-scalar-1.c

## Purpose
This file is a GCC testsuite case for the ARM MVE/Helium SIMD path. The leading comment frames it as: 128-bit vectors.. It is primarily a compile-time code-generation test for mve vsub scalar variant 1, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Included headers or shared test bodies are `<stdint.h>`. Locally defined entry points include `test_vsubimm_f32`, `test_vsubimm_f16`. Preprocessor coverage is driven by macros such as `FUNC_IMM`. Named globals, arrays, or local data anchors include `i`, `b`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 3 loop construct(s) to sweep tables, lanes, or vectors through the same primitive. Macro expansion is used to replicate the same shape across signedness, element widths, or lane variants without changing the backend contract

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_v8_1m_mve_fp_ok`. Build-time tuning is supplied with `arm_v8_1m_mve_fp`, `"-O3"`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It sits at the boundary between ACLE/NEON or MVE intrinsics, vectorizer decisions, and the ARM backend instruction selector.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `compile`. `dg-add-options`: `arm_v8_1m_mve_fp`. `dg-additional-options`: `"-O3"`. `dg-require-effective-target`: `arm_v8_1m_mve_fp_ok`. `dg-final` checks: 5 directive(s), including `{ scan-assembler-times {vadd\.i32  q[0-9]+, q[0-9]+, r[0-9]+`; `{ scan-assembler-times {vadd\.i16  q[0-9]+, q[0-9]+, r[0-9]+`; `{ scan-assembler-times {vadd\.i8  q[0-9]+, q[0-9]+, r[0-9]+`; `{ scan-assembler-times {vadd\.f32 q[0-9]+, q[0-9]+, r[0-9]+`.
