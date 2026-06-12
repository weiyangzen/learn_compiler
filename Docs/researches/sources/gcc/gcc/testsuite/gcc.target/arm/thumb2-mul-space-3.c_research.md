# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb2-mul-space-3.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: In Thumb-2 mode, when optimizing for size, generate a "muls". It is primarily a compile-time code-generation test for thumb2 mul space variant 3, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around muls, cmp.

## Important APIs/data structures
Locally defined entry points include `f`. Named globals, arrays, or local data anchors include `x`, `i`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable and 1 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb2_ok`. Build-time tuning is supplied with `"-mthumb -Os"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `muls`, `cmp`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-options`: `"-mthumb -Os"`. `dg-require-effective-target`: `arm_thumb2_ok`. `dg-final` checks: 2 directive(s), including `{ scan-assembler "muls"`; `{ scan-assembler-not "cmp"`.
