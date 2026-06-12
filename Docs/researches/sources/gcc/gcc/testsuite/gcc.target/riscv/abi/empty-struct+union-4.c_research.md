# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/abi/empty-struct+union-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/abi/empty-struct+union-4.c` is a compile-only `riscv/abi` regression that locks down RISC-V ABI classification for unusual aggregates and vector-length-specific arguments. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: echo_Smu2e_2f. Named structs/unions/enums: Smu2e_2f.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 1 `return` statement(s). Observable success is checked externally through scan patterns such as expand.

## Dependencies
Primary compiler flags: -march=rv64g -mabi=lp64d -fdump-rtl-expand. Skip conditions narrow supported environments: /* { dg-skip-if "" { *-*-* } { "-O0" } } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Dump-based expectations depend on optimizer and RTL canonicalization details, so valid internal reshaping can trigger false regressions.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64g -mabi=lp64d -fdump-rtl-expand. `dg-final` assertions: 4 total. Representative scan patterns: expand. Expected warnings: ABI for flattened empty union and zero length array changed in GCC 16. Additional harness gates: 1 directive(s).
