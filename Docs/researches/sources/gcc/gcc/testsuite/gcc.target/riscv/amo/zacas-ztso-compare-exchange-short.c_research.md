# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zacas-ztso-compare-exchange-short.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zacas-ztso-compare-exchange-short.c` is a compile-only `riscv/amo` regression that locks down RISC-V atomic memory-operation mapping across ISA extensions and memory models. The source is intentionally minimal so DejaGNU can recognize a specific assembly or dump pattern with little ambiguity.

## Important APIs/data structures
Defined functions: atomic_compare_exchange_weak_short_relaxed, atomic_compare_exchange_strong_short_relaxed, atomic_compare_exchange_weak_short_acquire, atomic_compare_exchange_strong_short_acquire, atomic_compare_exchange_weak_short_release, atomic_compare_exchange_strong_short_release, atomic_compare_exchange_weak_short_acq_rel, atomic_compare_exchange_strong_short_acq_rel. Builtins or special helper calls: __atomic_compare_exchange_n.

## Control flow
The file contains 8 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as \tlr\.w, \tsc\.w, amocas\.h\t.

## Dependencies
Primary compiler flags: -O3. Harness-added option groups: /* { dg-add-options riscv_zabha } */, /* { dg-add-options riscv_zacas } */, /* { dg-add-options riscv_ztso } */. Harness-removed option groups: /* { dg-remove-options riscv_zalasr } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. Builtin expansion is another integration surface for __atomic_compare_exchange_n. DejaGNU's post-compile scan stage is essential because emitted assembly or dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in mnemonic spelling, scheduling, or register allocation can fail the test without changing semantics. Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached.

## Test/build signals
`dg-do` modes: compile. Key option strings: -O3. `dg-final` assertions: 3 total. Representative scan patterns: \tlr\.w, \tsc\.w, amocas\.h\t. Additional harness gates: 4 directive(s).
