# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zabha-zacas-atomic-cas.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/amo/zabha-zacas-atomic-cas.c` is a compact `riscv/amo` compile testcase covering RISC-V atomic memory-operation mapping across ISA extensions and memory models. It relies primarily on successful target-specific compilation to guard a small backend or ABI contract.

## Important APIs/data structures
Defined functions: atomic_bool_cmpxchg. File-scope objects or declarations used as fixtures: b. Builtins or special helper calls: __sync_bool_compare_and_swap.

## Control flow
The file contains 1 function definition(s), 0 loop(s), 0 branch site(s), and 0 `return` statement(s). The source body is intentionally shallow so the target-specific transformation remains easy to isolate.

## Dependencies
Primary compiler flags: -O. Harness-added option groups: /* { dg-add-options riscv_zacas } */, /* { dg-add-options riscv_zabha } */. Harness-removed option groups: /* { dg-remove-options riscv_zalasr } */.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what observable behavior counts as success. Builtin expansion is another integration surface for __sync_bool_compare_and_swap.

## Risks
Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached.

## Test/build signals
`dg-do` modes: compile. Key option strings: -O. Additional harness gates: 3 directive(s).
