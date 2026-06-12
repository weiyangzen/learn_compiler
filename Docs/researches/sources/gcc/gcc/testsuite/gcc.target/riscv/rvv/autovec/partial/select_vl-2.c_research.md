# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/select_vl-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/select_vl-2.c` is a compact `riscv/rvv` compile testcase covering SELECT_VL insertion for partial-vector loops. Successful compilation is the main signal that this narrow backend or vectorizer contract still holds.

## Important APIs/data structures
Defined functions: foo.

## Control flow
The file contains 1 function definition(s), 1 loop(s), 1 branch site(s), and 0 `return` statement(s). The code shape is intentionally shallow so the targeted vectorizer or backend behavior remains easy to isolate.

## Dependencies
Direct includes: <stdint-gcc.h>. Primary compiler flags: -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=scalable -fno-schedule-insns -mrvv-max-lmul=m1 -O3 -ftree-vectorize.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success.

## Risks
The primary risk is overfitting to a very small code shape; the testcase may pin one lowering pattern while leaving neighboring cases uncovered.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=scalable -fno-schedule-insns -mrvv-max-lmul=m1 -O3 -ftree-vectorize. `dg-final` assertions: 1 total. Representative scan patterns: **.
