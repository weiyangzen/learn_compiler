# Research: sources/gcc/gcc/testsuite/gcc.target/pru/section-anchors-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/pru/section-anchors-2.c` is a compile-only `pru` regression that locks down section anchor addressing on PRU. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: test. File-scope objects or declarations used as fixtures: aa, bb.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 1 `return` statement(s). The source body is intentionally shallow so the target-specific transformation remains easy to isolate.

## Dependencies
Primary compiler flags: -O1.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -O1. `dg-final` assertions: 1 total.
