# Research: sources/gcc/gcc/testsuite/gcc.target/arm/split-live-ranges-for-shrink-wrap.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for split live ranges for shrink wrap, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Locally defined entry points include `test`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable and 1 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_arch_v5t_thumb_ok`. Build-time tuning is supplied with `"-Os -fdump-rtl-ira "`, `arm_arch_v5t_thumb`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-options`: `"-Os -fdump-rtl-ira "`. `dg-add-options`: `arm_arch_v5t_thumb`. `dg-require-effective-target`: `arm_arch_v5t_thumb_ok`. `dg-final` checks: 1 directive(s), including `{ scan-rtl-dump-not "Split live-range of register" "ira"`.
