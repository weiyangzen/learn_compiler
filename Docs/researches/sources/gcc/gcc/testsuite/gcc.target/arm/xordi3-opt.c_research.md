# Research: sources/gcc/gcc/testsuite/gcc.target/arm/xordi3-opt.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile { target { arm_arm_ok || arm_thumb2_ok-time code-generation test for xordi3 opt, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around mov.

## Important APIs/data structures
Locally defined entry points include `xor64`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-O1"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `mov`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile { target { arm_arm_ok || arm_thumb2_ok`. `dg-options`: `"-O1"`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-not "mov\[\\t \]+.+,\[\\t \]*.+"`.
