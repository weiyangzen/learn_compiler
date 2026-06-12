# Research: sources/gcc/gcc/testsuite/gcc.target/arm/vect-vcvt.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. The leading comment frames it as: int -> float. It is primarily a compile-time code-generation test for vect vcvt, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Locally defined entry points include `convert`. Preprocessor coverage is driven by macros such as `N`. Named globals, arrays, or local data anchors include `ib`, `fa`, `ia`, `i`.

## Control flow
Control flow stays intentionally small so backend pattern selection remains the dominant variable; the source contains 2 loop construct(s) to sweep tables, lanes, or vectors through the same primitive. Macro expansion is used to replicate the same shape across signedness, element widths, or lane variants without changing the backend contract

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_neon_ok`. Build-time tuning is supplied with `"-O2 -ftree-vectorize -fdump-tree-vect-details -mvectorize-with-neon-double"`, `arm_neon`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-O2 -ftree-vectorize -fdump-tree-vect-details -mvectorize-with-neon-double"`. `dg-add-options`: `arm_neon`. `dg-require-effective-target`: `arm_neon_ok`. `dg-final` checks: 1 directive(s), including `{ scan-tree-dump-times "vectorized 2 loops" 1 "vect"`.
