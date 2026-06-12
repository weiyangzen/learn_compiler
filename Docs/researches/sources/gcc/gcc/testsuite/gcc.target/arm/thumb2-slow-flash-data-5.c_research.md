# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb2-slow-flash-data-5.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for thumb2 slow flash data variant 5, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
The file intentionally keeps the API surface tiny, usually just one or two reduced functions plus DejaGnu directives, so backend behavior is isolated.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_arch_v7em_hard_ok`. Build-time tuning is supplied with `"-O2 -mslow-flash-data"`, `arm_arch_v7em_hard`. Skip logic is present via `"-mslow-flash-data and -mword-relocations incompatible" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O2 -mslow-flash-data"`. `dg-add-options`: `arm_arch_v7em_hard`. `dg-require-effective-target`: `arm_arch_v7em_hard_ok`. `dg-skip-if`: `"-mslow-flash-data and -mword-relocations incompatible" { *-*-*`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-not "#1\\.0e\\+0"`.
