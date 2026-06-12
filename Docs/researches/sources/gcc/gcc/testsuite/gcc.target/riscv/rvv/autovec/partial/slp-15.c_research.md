# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-15.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-15.c` is a compact `riscv/rvv` compile testcase covering partial-vector SLP formation, permutation shaping, and tail-safe execution. Successful compilation is the main signal that this narrow backend or vectorizer contract still holds.

## Important APIs/data structures
Attributes under test: noinline, noclone. Local macros shaping the testcase: N1, VEC_PERM, TEST_ALL.

## Control flow
The file contains 0 function definition(s), 1 loop(s), 0 branch site(s), and 0 `return` statement(s). The code shape is intentionally shallow so the targeted vectorizer or backend behavior remains easy to isolate.

## Dependencies
Direct includes: <stdint-gcc.h>. Conditional extra flags: -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model. Local macros also shape the testcase: N1, VEC_PERM, TEST_ALL.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of noinline, noclone.

## Risks
Attribute-driven cases can shift when target defaults or attribute-merging rules change, affecting both acceptance and generated code.

## Test/build signals
`dg-do` modes: compile. Additional harness gates: 1 directive(s).
