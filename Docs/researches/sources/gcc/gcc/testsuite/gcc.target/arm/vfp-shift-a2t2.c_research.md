# Research: sources/gcc/gcc/testsuite/gcc.target/arm/vfp-shift-a2t2.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Check that NEON vector shifts support immediate values == size.. It is primarily a compile-time code-generation test for vfp shift a2t2, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around vshll, u16, u32.

## Important APIs/data structures
Included headers or shared test bodies are `<arm_neon.h>`. Locally defined entry points include `test_vshll_n_u8`, `test_vshll_n_u16`, `test_vshll_n_u32`. Important scalar or vector carriers visible in the file include `uint16x8_t`, `uint8x8_t`, `uint32x4_t`, `uint16x4_t`, `uint64x2_t`, `uint32x2_t`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_neon_ok`. Build-time tuning is supplied with `"-save-temps"`, `arm_neon`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `vshll`, `u16`, `u32`.

## Risks
The key regression risk is backend pattern drift around `vshll`, `u16`, `u32`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-save-temps"`. `dg-add-options`: `arm_neon`. `dg-require-effective-target`: `arm_neon_ok`. `dg-final` checks: 3 directive(s), including `{ scan-assembler "vshll\.u16\[ 	\]+\[qQ\]\[0-9\]+, \[dD\]\[0-9\]+, #\[0-9\]+!?\(\[ 	\]+@\[a-zA-Z0-9 \]+\)?\n"`; `{ scan-assembler "vshll\.u32\[ 	\]+\[qQ\]\[0-9\]+, \[dD\]\[0-9\]+, #\[0-9\]+!?\(\[ 	\]+@\[a-zA-Z0-9 \]+\)?\n"`; `{ scan-assembler "vshll\.u8\[ 	\]+\[qQ\]\[0-9\]+, \[dD\]\[0-9\]+, #\[0-9\]+!?\(\[ 	\]+@\[a-zA-Z0-9 \]+\)?\n"`.
