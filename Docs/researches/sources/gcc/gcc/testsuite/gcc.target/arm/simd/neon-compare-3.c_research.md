# Research: sources/gcc/gcc/testsuite/gcc.target/arm/simd/neon-compare-3.c

## Purpose
This file is a GCC testsuite case for the ARM NEON/SIMD path. The leading comment frames it as: eq, ne, lt, le, gt, ge.. It is primarily a compile-time code-generation test for neon compare variant 3, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The file also acts as a thin wrapper around shared test content, retargeting that body with ARM or AVR-specific options and final checks.

## Important APIs/data structures
Included headers or shared test bodies are `"mve-compare-3.c"`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_v8_2a_fp16_neon_ok`. Build-time tuning is supplied with `arm_v8_2a_fp16_neon`, `"-O3 -funsafe-math-optimizations"`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It sits at the boundary between ACLE/NEON or MVE intrinsics, vectorizer decisions, and the ARM backend instruction selector. Because the file often wraps shared helper content, its local directives are the integration seam that reuses generic test logic under a different subtarget configuration.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `compile`. `dg-add-options`: `arm_v8_2a_fp16_neon`. `dg-additional-options`: `"-O3 -funsafe-math-optimizations"`. `dg-require-effective-target`: `arm_v8_2a_fp16_neon_ok`. `dg-final` checks: 4 directive(s), including `{ scan-assembler-times {\tvceq.f16\tq[0-9]+, q[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvmvn\tq[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvcgt.f16\tq[0-9]+, q[0-9]+, q[0-9]+\n`; `{ scan-assembler-times {\tvcge.f16\tq[0-9]+, q[0-9]+, q[0-9]+\n`.
