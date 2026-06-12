# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/arch-unset-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/arch-unset-4.c` is a compile-only `riscv` regression that locks down RISC-V `-march` parsing, extension gating, and function/statement attribute handling. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: foo.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as \.attribute arch, \.

## Dependencies
Primary compiler flags: -march=rv64i -march=unset -mcpu=sifive-x280 -march=unset -march=rv64i -march=unset -march=rv64i -mabi=lp64 -misa-spec=20191213.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64i -march=unset -mcpu=sifive-x280 -march=unset -march=rv64i -march=unset -march=rv64i -mabi=lp64 -misa-spec=20191213. `dg-final` assertions: 1 total. Representative scan patterns: \.attribute arch, \.
