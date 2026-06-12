# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb2-cmpneg2add-1.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Use ADDS clobbering source operand, rather than CMN. It is primarily a compile-time code-generation test for thumb2 cmpneg2add variant 1, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around adds, cmn.

## Important APIs/data structures
Locally defined entry points include `bar5`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable and 1 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb2_ok`. Build-time tuning is supplied with `"-mthumb -Os"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `adds`, `cmn`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-options`: `"-mthumb -Os"`. `dg-require-effective-target`: `arm_thumb2_ok`. `dg-final` checks: 2 directive(s), including `{ scan-assembler "adds"`; `{ scan-assembler-not "cmn"`.
