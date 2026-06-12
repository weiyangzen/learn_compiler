# Research: sources/gcc/gcc/testsuite/gcc.target/arm/tls-disable-literal-pool.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a compile-time code-generation test for tls disable literal pool, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Locally defined entry points include `bar`. Named globals, arrays, or local data anchors include `x`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `tls_native`, `arm_cortex_m`, `arm_thumb2_ok`. Build-time tuning is supplied with `"-mslow-flash-data"`. Skip logic is present via `"-mslow-flash-data and -mword-relocations incompatible" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-mslow-flash-data"`. `dg-require-effective-target`: `tls_native`, `arm_cortex_m`, `arm_thumb2_ok`. `dg-skip-if`: `"-mslow-flash-data and -mword-relocations incompatible" { *-*-*`. Primary signal is successful compilation or assembly under the specified target and optimization options.
