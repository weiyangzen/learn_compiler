# Research: sources/gcc/gcc/testsuite/gcc.target/arm/stack-protector-5.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: The register clobbers above should not generate any single LDRs or STRs;. It is primarily a compile-time code-generation test for stack protector variant 5, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Named globals, arrays, or local data anchors include `x`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-fstack-protector-all -Os"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-fstack-protector-all -Os"`. `dg-final` checks: 1 directive(s), including `{ scan-assembler-times {\tstr\t`.
