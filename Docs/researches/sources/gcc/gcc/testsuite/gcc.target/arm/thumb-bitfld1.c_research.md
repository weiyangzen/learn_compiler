# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb-bitfld1.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for thumb bitfld1, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around lsl, lsr.

## Important APIs/data structures
Named globals, arrays, or local data anchors include `a`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb1_ok`. Build-time tuning is supplied with `"-O1 -mthumb -std=c17"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `lsl`, `lsr`.

## Risks
The key regression risk is backend pattern drift around `lsl`, `lsr`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O1 -mthumb -std=c17"`. `dg-require-effective-target`: `arm_thumb1_ok`. `dg-final` checks: 2 directive(s), including `{ scan-assembler-times "lsl" 1`; `{ scan-assembler-times "lsr" 1`.
