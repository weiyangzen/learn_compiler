# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/inline-atomics-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/inline-atomics-1.c` is a compile-only `riscv/amo` regression that locks down RISC-V atomic memory-operation mapping across ISA extensions and memory models. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: main. File-scope objects or declarations used as fixtures: foo, bar, baz. Builtins or special helper calls: __sync_fetch_and_add, __sync_fetch_and_nand, __sync_bool_compare_and_swap.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as \tcall\t__sync_fetch_and_add_1, \tcall\t__sync_fetch_and_nand_1, \tcall\t__sync_bool_compare_and_swap_1.

## Dependencies
Primary compiler flags: -mno-inline-atomics. Harness-removed option groups: /* { dg-remove-options riscv_zabha } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. Builtin expansion is another integration surface for __sync_fetch_and_add, __sync_fetch_and_nand, __sync_bool_compare_and_swap. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics. Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached.

## Test/build signals
`dg-do` modes: compile. Key option strings: -mno-inline-atomics. `dg-final` assertions: 3 total. Representative scan patterns: \tcall\t__sync_fetch_and_add_1, \tcall\t__sync_fetch_and_nand_1, \tcall\t__sync_bool_compare_and_swap_1. Additional harness gates: 1 directive(s).
