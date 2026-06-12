# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/bclr-lowest-set-bit-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/bclr-lowest-set-bit-1.c` is a compile-only `riscv` regression that locks down RISC-V bit-manipulation instruction selection. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: foo1, foo2, foo3, foo4, foo5, foo6, foo7, foo8, foo9, foo10, foo11, foo12. File-scope objects or declarations used as fixtures: foo1_res1, foo1_res2, foo2_res1, foo2_res2, foo3_res1, foo3_res2, foo4_res1, foo4_res2, foo5_res1, foo5_res2, foo6_res1, foo6_res2, and 12 more. Builtins or special helper calls: __builtin_ctz, __builtin_ctzl.

## Control flow
The file contains 12 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as \\sand\\s, \\sbclr\\s.

## Dependencies
Primary compiler flags: -march=rv64gcb -mabi=lp64d, -march=rv32gcb -mabi=ilp32. Skip conditions narrow supported environments: /* { dg-skip-if "" { *-*-* } { "-O0" "-Og" } } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. Builtin expansion is another integration surface for __builtin_ctz, __builtin_ctzl. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics. Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gcb -mabi=lp64d, -march=rv32gcb -mabi=ilp32. `dg-final` assertions: 2 total. Representative scan patterns: \\sand\\s, \\sbclr\\s. Additional harness gates: 1 directive(s).
