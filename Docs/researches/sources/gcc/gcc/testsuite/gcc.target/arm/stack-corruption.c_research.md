# Research: sources/gcc/gcc/testsuite/gcc.target/arm/stack-corruption.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for stack corruption, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around tadd, tr7.

## Important APIs/data structures
Locally defined entry points include `main`.

## Control flow
Execution is centered on `main`.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-O -mthumb -fno-omit-frame-pointer"`. Skip logic is present via `"" { ! { arm_thumb1_ok || arm_thumb2_ok`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `tadd`, `tr7`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O -mthumb -fno-omit-frame-pointer"`. `dg-skip-if`: `"" { ! { arm_thumb1_ok || arm_thumb2_ok`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-not "\tadd\tr7, sp, #8\n"`.
