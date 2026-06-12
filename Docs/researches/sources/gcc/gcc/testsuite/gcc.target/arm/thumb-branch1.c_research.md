# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb-branch1.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for thumb branch1, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around eor.

## Important APIs/data structures
Locally defined entry points include `returnbool`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable and 1 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-Os -mthumb"`. Skip logic is present via `"" { ! { arm_thumb1_ok || arm_thumb2_ok`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `eor`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-Os -mthumb"`. `dg-skip-if`: `"" { ! { arm_thumb1_ok || arm_thumb2_ok`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-not "eor"`.
