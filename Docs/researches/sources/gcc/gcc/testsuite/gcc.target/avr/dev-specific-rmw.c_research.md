# Research: sources/gcc/gcc/testsuite/gcc.target/avr/dev-specific-rmw.c

## Purpose
This file is a GCC testsuite case for the AVR backend path. The leading comment frames it as: Verify that rmw instructions supported. It is an assemble-only probe for dev specific rmw, keeping the source small so backend acceptance and emitted syntax are the primary signals.

## Important APIs/data structures
Locally defined entry points include `main`.

## Control flow
Execution is centered on `main`. Inline assembly or raw asm strings are used to pin register, symbol, or instruction-level expectations more directly than plain C would allow

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives.

## Integration points
It integrates with AVR backend lowering or libgcc helper conventions, especially where small-address-space, flash, and ABI-specific behavior must match target expectations.

## Risks
The key regression risk is target-specific lowering drift. These reduced tests are small enough that even minor backend changes in combine, reload, or ABI handling become visible, which is why they exist as narrowly scoped guards.

## Test/build signals
`dg-do`: `assemble`. Primary signal is successful compilation or assembly under the specified target and optimization options.
