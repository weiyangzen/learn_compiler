# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/bext-ext.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/bext-ext.c` is a compile-only `riscv` regression that locks down RISC-V bit-manipulation instruction selection. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: bext1, bext2, bext3. Typedefs present: uint64_t, uint32_t.

## Control flow
The file contains 3 function definition(s), 0 loop(s), 0 branch site(s), and 3 `return` statement(s). Observable success is checked externally through scan patterns such as bext\t, sllw\t, srlw\t.

## Dependencies
Primary compiler flags: -march=rv64gc_zbs -mabi=lp64. Skip conditions narrow supported environments: /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-O1" } } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gc_zbs -mabi=lp64. `dg-final` assertions: 3 total. Representative scan patterns: bext\t, sllw\t, srlw\t. Additional harness gates: 1 directive(s).
