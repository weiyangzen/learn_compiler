# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/bf16_call.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/bf16_call.c` is a compile-only `riscv` regression that locks down RISC-V `__bf16` arithmetic, calling convention, or NaN-boxing behavior. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: add, test. Attributes under test: noinline.

## Control flow
The file contains 2 function definition(s), 0 loop(s), 0 branch site(s), and 2 `return` statement(s). Observable success is checked externally through scan patterns such as call\t__extendbfsf2, call\t__truncsfbf2.

## Dependencies
Primary compiler flags: -march=rv32i -mabi=ilp32 -O, -march=rv64i -mabi=lp64 -O.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of noinline. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics. Attribute-driven cases can become fragile when target defaults or attribute merging rules evolve, because both acceptance and emitted code may shift together.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv32i -mabi=ilp32 -O, -march=rv64i -mabi=lp64 -O. `dg-final` assertions: 2 total. Representative scan patterns: call\t__extendbfsf2, call\t__truncsfbf2.
