# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zalrsc-rvwmo-compare-exchange-int-seq-cst-relaxed.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zalrsc-rvwmo-compare-exchange-int-seq-cst-relaxed.c` is a compile-only `riscv/amo` regression that locks down RISC-V atomic memory-operation mapping across ISA extensions and memory models. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: foo. Builtins or special helper calls: __atomic_compare_exchange_n.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as lr.w.aqrl\t, sc.w.rl\t.

## Dependencies
Harness-added option groups: /* { dg-add-options riscv_zalrsc } */. Harness-removed option groups: /* { dg-remove-options riscv_ztso } */, /* { dg-remove-options riscv_zacas } */, /* { dg-remove-options riscv_zalasr } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. Builtin expansion is another integration surface for __atomic_compare_exchange_n. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics. Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached.

## Test/build signals
`dg-do` modes: compile. `dg-final` assertions: 2 total. Representative scan patterns: lr.w.aqrl\t, sc.w.rl\t. Additional harness gates: 4 directive(s).
