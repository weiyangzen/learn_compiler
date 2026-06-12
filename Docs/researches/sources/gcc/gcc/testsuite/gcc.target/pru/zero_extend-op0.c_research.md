# Research: sources/gcc/gcc/testsuite/gcc.target/pru/zero_extend-op0.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/pru/zero_extend-op0.c` is a compile-only `pru` regression that locks down PRU zero-extension and mask/and instruction fusion. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: test_zext_xor_hi, test_zext_or_hi, test_zext_ashr_hi_const.

## Control flow
The file contains 3 function definition(s), 0 loop(s), 0 branch site(s), and 3 `return` statement(s). Observable success is checked externally through scan patterns such as xor\\tr14, r14.w0, r14.w2, or\\tr14, r14.w0, r14.w2, lsr\\tr14, r14.w0, 3.

## Dependencies
Primary compiler flags: -O1.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -O1. `dg-final` assertions: 3 total. Representative scan patterns: xor\\tr14, r14.w0, r14.w2, or\\tr14, r14.w0, r14.w2, lsr\\tr14, r14.w0, 3.
