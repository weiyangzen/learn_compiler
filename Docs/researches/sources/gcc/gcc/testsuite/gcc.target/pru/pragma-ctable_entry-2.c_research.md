# Research: sources/gcc/gcc/testsuite/gcc.target/pru/pragma-ctable_entry-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/pru/pragma-ctable_entry-2.c` is a compile-only `pru` regression that locks down PRU constant-table placement pragmas and emitted register mappings. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: test_ctable.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 1 `return` statement(s). Observable success is checked externally through scan patterns such as sbco\\tr15.b\[012\]?, 12, 0, 2, sbco\\tr15.b0, 12, r14, 4, lbco\\tr14.b0, 12, 20, 4.

## Dependencies
Primary compiler flags: -O1.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -O1. `dg-final` assertions: 3 total. Representative scan patterns: sbco\\tr15.b\[012\]?, 12, 0, 2, sbco\\tr15.b0, 12, r14, 4, lbco\\tr14.b0, 12, 20, 4.
