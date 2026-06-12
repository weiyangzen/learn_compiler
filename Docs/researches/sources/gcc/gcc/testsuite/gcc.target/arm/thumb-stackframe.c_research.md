# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb-stackframe.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for thumb stackframe, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around sub.

## Important APIs/data structures
Locally defined entry points include `foo`. External hooks referenced by name include `bar`. Named globals, arrays, or local data anchors include `x`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb1_ok`. Build-time tuning is supplied with `"-mthumb -Os"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `sub`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-mthumb -Os"`. `dg-require-effective-target`: `arm_thumb1_ok`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-not "sub\[\\t \]*sp,\[\\t \]*sp,"`.
