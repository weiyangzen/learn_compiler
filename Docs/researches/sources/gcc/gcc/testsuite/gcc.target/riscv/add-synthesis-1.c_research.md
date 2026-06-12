# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/add-synthesis-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/add-synthesis-1.c` is a compile-only `riscv` regression that locks down RISC-V arithmetic or bit-manipulation instruction synthesis. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Local macros controlling the testcase: TYPE, T, TM.

## Control flow
The file contains 0 function definition(s), 0 loop(s), 0 branch site(s), and 2 `return` statement(s). Observable success is checked externally through scan patterns such as sh.add\t, addi\t.

## Dependencies
Primary compiler flags: -march=rv32gcb -mabi=ilp32d, -march=rv64gcb -mabi=lp64d. Skip conditions narrow supported environments: /* { dg-skip-if "" { *-*-* } { "-O0" } } */. Local macros also shape the testcase: TYPE, T, TM.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
Key option strings: -march=rv32gcb -mabi=ilp32d, -march=rv64gcb -mabi=lp64d. `dg-final` assertions: 3 total. Representative scan patterns: sh.add\t, addi\t. Additional harness gates: 1 directive(s).
