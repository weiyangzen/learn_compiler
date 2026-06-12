# Research: sources/gcc/gcc/testsuite/gcc.target/avr/fxtod.c

## Purpose
This file is a GCC testsuite case for the AVR backend path. It is primarily a run { target { ! avr_tiny-time code-generation test for fxtod, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Included headers or shared test bodies are `<stdfix.h>`. Locally defined entry points include `main`. External hooks referenced by name include `ldexpl`. Preprocessor coverage is driven by macros such as `NI`, `FBITuhr`, `FBIThr`, `FBITur`, `FBITr`, `FBITuhk`, `FBIThk`, `FBITuk`. Important scalar or vector carriers visible in the file include `hr_t`, `uhr_t`, `r_t`, `ur_t`, `hk_t`, `uhk_t`, `k_t`, `uk_t`. Named globals, arrays, or local data anchors include `D`, `hr_t`, `uhr_t`, `r_t`, `ur_t`, `hk_t`, `uhk_t`, `k_t`.

## Control flow
Execution is centered on `main`with explicit failure exits or abort paths guarding the expected result and 3 conditional branch point(s) for result checking or alternate code paths. Inline assembly or raw asm strings are used to pin register, symbol, or instruction-level expectations more directly than plain C would allow

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `{ -std=gnu99 -Os -mcall-prologues -fwrapv -Wno-overflow`. Source-level dependencies are limited to the explicitly included headers or shared helper bodies already named above, which keeps the testcase narrow and reproducible.

## Integration points
It integrates with AVR backend lowering or libgcc helper conventions, especially where small-address-space, flash, and ABI-specific behavior must match target expectations.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `run { target { ! avr_tiny`. `dg-additional-options`: `{ -std=gnu99 -Os -mcall-prologues -fwrapv -Wno-overflow`. Primary signal is successful compilation or assembly under the specified target and optimization options.
