# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/and-extend-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/and-extend-2.c` is a compile-only `riscv` regression that locks down RISC-V arithmetic or bit-manipulation instruction synthesis. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: foo, foo2, foo3.

## Control flow
The file contains 3 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as and\t.

## Dependencies
Primary compiler flags: -march=rv32gc_zba_zbb -mabi=ilp32. Skip conditions narrow supported environments: /* { dg-skip-if "" { *-*-* } { "-O0" } } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv32gc_zba_zbb -mabi=ilp32. `dg-final` assertions: 3 total. Representative scan patterns: and\t. Additional harness gates: 1 directive(s).
