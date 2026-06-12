# Research: sources/gcc/gcc/testsuite/gcc.target/arm/symbian5.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: Check that wchar_t is a 4-byte type when -fno-short-wchar is. It is primarily a compile { target arm*-*-symbianelf*-time code-generation test for symbian5, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
External hooks referenced by name include `sizeof`. Important scalar or vector carriers visible in the file include `wchar_t`. Named globals, arrays, or local data anchors include `i`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-fno-short-wchar"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `compile { target arm*-*-symbianelf*`. `dg-options`: `"-fno-short-wchar"`. Primary signal is successful compilation or assembly under the specified target and optimization options.
