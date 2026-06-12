# Research: sources/gcc/gcc/testsuite/gcc.target/arm/size-optimization-ieee-1.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is primarily a link { target arm_soft_ok_link-time code-generation test for size optimization ieee variant 1, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Locally defined entry points include `foo`, `bar`, `main`. Named globals, arrays, or local data anchors include `a`, `b`, `c`.

## Control flow
Execution is centered on `main`.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `"-mfloat-abi=soft"`. Skip logic is present via `"Feature is -mfloat-abi=soft only" { *-*-*`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `link { target arm_soft_ok_link`. `dg-options`: `"-mfloat-abi=soft"`. `dg-skip-if`: `"Feature is -mfloat-abi=soft only" { *-*-*`. `dg-final` checks: 4 directive(s), including `{ scan-symbol "__aeabi_fmul"`; `{ scan-symbol "__aeabi_dmul"`; `{ scan-symbol-not "__aeabi_fdiv"`; `{ scan-symbol-not "__aeabi_ddiv"`.
