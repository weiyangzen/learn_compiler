# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/abi/vls-gpr-10.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/abi/vls-gpr-10.c` is a compile-only `riscv/abi` regression that locks down RISC-V ABI classification for unusual aggregates and vector-length-specific arguments. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: test_vls_by_reference_rv32. Typedefs present: v4si. Attributes under test: vector_size.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 1 `return` statement(s). Observable success is checked externally through scan patterns such as vle32.v\tv\[0-9\]+,0\\(a2\\), vse32.v\tv\[0-9\]+,0\\(a0\\).

## Dependencies
Primary compiler flags: -march=rv32gcv -mabi=ilp32d -O2.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of vector_size. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics. Attribute-driven cases can become fragile when target defaults or attribute merging rules evolve, because both acceptance and emitted code may shift together.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv32gcv -mabi=ilp32d -O2. `dg-final` assertions: 2 total. Representative scan patterns: vle32.v\tv\[0-9\]+,0\\(a2\\), vse32.v\tv\[0-9\]+,0\\(a0\\).
