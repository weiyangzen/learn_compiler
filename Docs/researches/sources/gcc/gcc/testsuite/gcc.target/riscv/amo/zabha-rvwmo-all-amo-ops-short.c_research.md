# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zabha-rvwmo-all-amo-ops-short.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zabha-rvwmo-all-amo-ops-short.c` is a compile-only `riscv/amo` regression that locks down RISC-V atomic memory-operation mapping across ISA extensions and memory models. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
The source is intentionally tiny; its effective interface is the test entrypoint plus the dg directives that define how GCC must compile it.

## Control flow
The file contains 0 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as \tamoadd.h, \tamoadd.h.aq, \tamoadd.h.rl, \tamoadd.h.aqrl, and 12 more.

## Dependencies
Direct includes: "inline-atomics-4.c". Primary compiler flags: -Wno-address-of-packed-member. Harness-added option groups: /* { dg-add-options riscv_zabha } */. Harness-removed option groups: /* { dg-remove-options riscv_ztso } */, /* { dg-remove-options riscv_zalasr } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. It also integrates with sibling tests through local headers such as "inline-atomics-4.c", which provide shared declarations or helper fixtures. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics.

## Test/build signals
`dg-do` modes: compile. Key option strings: -Wno-address-of-packed-member. `dg-final` assertions: 16 total. Representative scan patterns: \tamoadd.h, \tamoadd.h.aq, \tamoadd.h.rl, \tamoadd.h.aqrl, \tamoand.h, \tamoand.h.aq, and 10 more. Additional harness gates: 3 directive(s).
