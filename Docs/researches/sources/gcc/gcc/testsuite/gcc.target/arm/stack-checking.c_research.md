# Research: sources/gcc/gcc/testsuite/gcc.target/arm/stack-checking.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a run { target { *-*-linux* *-*-uclinux*-time code-generation test for stack checking, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Locally defined entry points include `main`. Named globals, arrays, or local data anchors include `p`, `i`.

## Control flow
Execution is centered on `main` and 2 conditional branch point(s) for result checking or alternate code paths.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-fstack-check"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `run { target { *-*-linux* *-*-uclinux*`. `dg-options`: `"-fstack-check"`. Primary signal is successful compilation or assembly under the specified target and optimization options.
