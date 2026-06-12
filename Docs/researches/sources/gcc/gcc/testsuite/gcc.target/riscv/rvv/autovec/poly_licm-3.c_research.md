# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/poly_licm-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/poly_licm-3.c` is a compact `riscv/rvv` compile testcase covering poly-int aware LICM and RVV loop-invariant motion stability. Successful compilation is the main signal that this narrow backend or vectorizer contract still holds.

## Important APIs/data structures
Defined functions: crashIt. Typedefs present: short.

## Control flow
The file contains 1 function definition(s), 2 loop(s), 0 branch site(s), and 0 `return` statement(s). The code shape is intentionally shallow so the targeted vectorizer or backend behavior remains easy to isolate.

## Dependencies
Primary compiler flags: -march=rv64gcv -mabi=lp64d -O3 -fno-vect-cost-model.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success.

## Risks
The primary risk is overfitting to a very small code shape; the testcase may pin one lowering pattern while leaving neighboring cases uncovered.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gcv -mabi=lp64d -O3 -fno-vect-cost-model.
