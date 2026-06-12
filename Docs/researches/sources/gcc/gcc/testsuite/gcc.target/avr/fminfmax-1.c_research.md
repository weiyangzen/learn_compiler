# Research: sources/gcc/gcc/testsuite/gcc.target/avr/fminfmax-1.c

## Purpose
This file is a GCC testsuite case for the AVR backend path. It is primarily a run { target { ! avr_tiny-time code-generation test for fminfmax variant 1, aimed at verifying that GCC lowers the reduced source pattern into the intended target-specific form.

## Important APIs/data structures
Locally defined entry points include `d64_nan_p`, `test_fmin`, `test_fmax`, `tests`, `main`. External hooks referenced by name include `__asm`. Preprocessor coverage is driven by macros such as `ARRAY_SIZE`, `SMASK`. Important scalar or vector carriers visible in the file include `int8_t`, `uint8_t`, `uint16_t`, `uint64_t`, `int64_t`. Named globals, arrays, or local data anchors include `int8_t`, `uint8_t`, `uint16_t`, `uint64_t`, `int64_t`, `vals`, `a`, `b`.

## Control flow
Execution is centered on `main`with explicit failure exits or abort paths guarding the expected result; the source contains 2 loop construct(s) to sweep tables, lanes, or vectors through the same primitive and 6 conditional branch point(s) for result checking or alternate code paths. Inline assembly or raw asm strings are used to pin register, symbol, or instruction-level expectations more directly than plain C would allow

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Build-time tuning is supplied with `{ -std=gnu99 -Os -mcall-prologues`.

## Integration points
It integrates with AVR backend lowering or libgcc helper conventions, especially where small-address-space, flash, and ABI-specific behavior must match target expectations.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `run { target { ! avr_tiny`. `dg-additional-options`: `{ -std=gnu99 -Os -mcall-prologues`. Primary signal is successful compilation or assembly under the specified target and optimization options.
