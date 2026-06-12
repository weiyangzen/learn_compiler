# Research: sources/gcc/gcc/testsuite/gcc.target/pru/pru_irq_map.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/pru/pru_irq_map.c` is a compile-only `pru` regression that locks down PRU interrupt-number to register-bit mapping. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Attributes under test: section, pru_irq_map.

## Control flow
The file contains 0 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as \.section\[ \t\]+.pru_irq_map,\[ \]*\, ,[ ]*@progbits.

## Dependencies
The file depends mainly on the GCC frontend, the target backend for its directory, and default DejaGNU harness behavior.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of section, pru_irq_map. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics. Attribute-driven cases can become fragile when target defaults or attribute merging rules evolve, because both acceptance and emitted code may shift together.

## Test/build signals
`dg-do` modes: compile. `dg-final` assertions: 1 total. Representative scan patterns: \.section\[ \t\]+.pru_irq_map,\[ \]*\, ,[ ]*@progbits.
