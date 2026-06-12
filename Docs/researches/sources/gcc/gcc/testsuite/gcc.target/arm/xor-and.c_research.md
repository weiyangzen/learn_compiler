# Research: sources/gcc/gcc/testsuite/gcc.target/arm/xor-and.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for xor and, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around eor, mvn, uxth.

## Important APIs/data structures
Locally defined entry points include `foo`. Named globals, arrays, or local data anchors include `x`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_arch_v6_ok`. Build-time tuning is supplied with `"-O"`, `arm_arch_v6`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `eor`, `mvn`, `uxth`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O"`. `dg-add-options`: `arm_arch_v6`. `dg-require-effective-target`: `arm_arch_v6_ok`. `dg-final` checks: 3 directive(s), including `{ scan-assembler "eor"`; `{ scan-assembler-not "mvn"`; `{ scan-assembler-not "uxth"`.
