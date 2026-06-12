# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/addsifgt.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/addsifgt.c` is a compile-only `riscv` regression that locks down target attribute handling around mode, SI. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: addsifgt. Typedefs present: int_t. Attributes under test: mode, SI.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 1 `return` statement(s). Observable success is checked externally through scan patterns such as \\s(?:fge\\.d|fgt\\.d|fle\\.d|flt\\.d)\\s, \\s(?:seqz|snez)\\s, \\s(?:beq|bne)\\s, Conversion succeeded on pass 1\\., and 3 more.

## Dependencies
Primary compiler flags: -march=rv32gc -mtune=sifive-5-series -mbranch-cost=3 -mmovcc -ffinite-math-only -fdump-rtl-ce1, -march=rv64gc -mtune=sifive-5-series -mbranch-cost=3 -mmovcc -ffinite-math-only -fdump-rtl-ce1. Skip conditions narrow supported environments: /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" "-Os" "-Oz" } } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of mode, SI. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics. Dump-based expectations depend on optimizer and RTL canonicalization details, so valid internal reshaping can trigger false regressions. Attribute-driven cases can become fragile when target defaults or attribute merging rules evolve, because both acceptance and emitted code may shift together.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv32gc -mtune=sifive-5-series -mbranch-cost=3 -mmovcc -ffinite-math-only -fdump-rtl-ce1, -march=rv64gc -mtune=sifive-5-series -mbranch-cost=3 -mmovcc -ffinite-math-only -fdump-rtl-ce1. `dg-final` assertions: 6 total. Representative scan patterns: Conversion succeeded on pass 1\\., ce1, if-conversion succeeded through noce_try_addcc, if-conversion succeeded through noce_convert_multiple_sets, \\s(?:fge\\.d|fgt\\.d|fle\\.d|flt\\.d)\\s, \\s(?:seqz|snez)\\s, and 1 more. Additional harness gates: 1 directive(s).
