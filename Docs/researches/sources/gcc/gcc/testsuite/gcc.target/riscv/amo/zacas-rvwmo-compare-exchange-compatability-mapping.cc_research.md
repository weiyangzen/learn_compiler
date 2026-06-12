# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zacas-rvwmo-compare-exchange-compatability-mapping.cc

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zacas-rvwmo-compare-exchange-compatability-mapping.cc` is a compact `riscv/amo` compile testcase covering RISC-V atomic memory-operation mapping across ISA extensions and memory models. It relies primarily on successful target-specific compilation to guard a small backend or ABI contract.

## Important APIs/data structures
Defined functions: atomic_compare_exchange_weak_int_relaxed_seq_cst, atomic_compare_exchange_weak_int_seq_cst_seq_cst, atomic_compare_exchange_strong_int_relaxed_seq_cst, atomic_compare_exchange_strong_int_seq_cst_seq_cst. Builtins or special helper calls: __atomic_compare_exchange_n.

## Control flow
The file contains 4 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). The source body is intentionally shallow so the target-specific transformation remains easy to isolate.

## Dependencies
Primary compiler flags: -O3 -std=c++17. Harness-added option groups: /* { dg-add-options riscv_zacas } */. Harness-removed option groups: /* { dg-remove-options riscv_ztso } */, /* { dg-remove-options riscv_zalasr } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. Builtin expansion is another integration surface for __atomic_compare_exchange_n.

## Risks
Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached.

## Test/build signals
`dg-do` modes: compile. Key option strings: -O3 -std=c++17. `dg-final` assertions: 1 total. Representative scan patterns: **. Additional harness gates: 3 directive(s).
