# Research: sources/gcc/gcc/testsuite/gcc.target/pru/qbbc-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/pru/qbbc-3.c` is a compile-only `pru` regression that locks down PRU quick-branch-on-bit-clear/set instruction selection. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: test_qbbc_reg.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 1 branch site(s), and 2 `return` statement(s). Observable success is checked externally through scan patterns such as qbbc\\t.L\[0-9\]*, r16.w0, 12.

## Dependencies
Primary compiler flags: -O1.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
Key option strings: -O1. `dg-final` assertions: 1 total. Representative scan patterns: qbbc\\t.L\[0-9\]*, r16.w0, 12.
