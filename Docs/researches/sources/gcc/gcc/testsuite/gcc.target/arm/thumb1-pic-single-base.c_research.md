# Research: sources/gcc/gcc/testsuite/gcc.target/arm/thumb1-pic-single-base.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for thumb1 pic single base, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Locally defined entry points include `foo`. Named globals, arrays, or local data anchors include `g_test`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_thumb1_ok`. Build-time tuning is supplied with `"-mthumb -fpic -msingle-pic-base"`. Skip logic is present via `"-mpure-code and -fpic incompatible" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-mthumb -fpic -msingle-pic-base"`. `dg-require-effective-target`: `arm_thumb1_ok`. `dg-skip-if`: `"-mpure-code and -fpic incompatible" { *-*-*`. Primary signal is successful compilation or assembly under the specified target and optimization options.
