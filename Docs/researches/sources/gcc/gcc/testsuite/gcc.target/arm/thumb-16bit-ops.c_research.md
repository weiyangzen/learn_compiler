# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb-16bit-ops.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Check that the compiler properly uses 16-bit encodings where available.. It is primarily a compile-time code-generation test for thumb 16bit ops, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around adds, subs, sub, mov.

## Important APIs/data structures
Locally defined entry points include `f`, `f2`, `g1`, `g2`, `g3`, `g4`, `h1`, `h2`. Named globals, arrays, or local data anchors include `b`, `a`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb2_ok`. Build-time tuning is supplied with `"-Os -fno-builtin -mthumb"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `adds`, `subs`, `sub`, `mov`, `movs`.

## Risks
The key regression risk is backend pattern drift around `adds`, `subs`, `sub`, `mov`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-Os -fno-builtin -mthumb"`. `dg-require-effective-target`: `arm_thumb2_ok`. `dg-final` checks: 25 directive(s), including `{ scan-assembler "add	r0, r0, r1"`; `{ scan-assembler "adds	r0, r1, r2"`; `{ scan-assembler "adds	r0, r0, #255"`; `{ scan-assembler "add	r0, r0, #256"`.
