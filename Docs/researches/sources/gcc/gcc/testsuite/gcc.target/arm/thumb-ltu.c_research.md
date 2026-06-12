# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb-ltu.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for thumb ltu, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around uxtb.

## Important APIs/data structures
Locally defined entry points include `f`. External hooks referenced by name include `foo`, `bar`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable and 1 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb1_ok`. Build-time tuning is supplied with `"-mcpu=arm1136jf-s -mthumb -O2"`. Skip logic is present via `"-mpure-code supports M-profile only" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `uxtb`.

## Risks
The key regression risk is unwanted instruction selection. GCC may still compile the testcase while choosing a slower, larger, or architecturally discouraged opcode, so the negative assembly scans are protecting optimization policy as much as correctness.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-mcpu=arm1136jf-s -mthumb -O2"`. `dg-require-effective-target`: `arm_thumb1_ok`. `dg-skip-if`: `"-mpure-code supports M-profile only" { *-*-*`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-not "uxtb"`.
