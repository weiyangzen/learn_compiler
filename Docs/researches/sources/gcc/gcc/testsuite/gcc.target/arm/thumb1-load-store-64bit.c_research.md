# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb1-load-store-64bit.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for thumb1 load store 64bit, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form. The embedded directives emphasize instruction selection around ldmia, stmia.

## Important APIs/data structures
Locally defined entry points include `copy_df`, `copy_di`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb1_ok`. Build-time tuning is supplied with `"-mthumb -Os"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test. Assembler scans tie the source directly to observable backend output such as `ldmia`, `stmia`.

## Risks
The key regression risk is backend pattern drift around `ldmia`, `stmia`: a combine, vectorizer, reload, or cost-model change can preserve semantics while breaking the exact encoding or mode choice this testcase exists to pin down.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-mthumb -Os"`. `dg-require-effective-target`: `arm_thumb1_ok`. `dg-final` checks: 2 directive(s), including `{ scan-assembler-times "ldmia\tr\[0-7\]" 2`; `{ scan-assembler-times "stmia\tr\[0-7\]!" 2`.
