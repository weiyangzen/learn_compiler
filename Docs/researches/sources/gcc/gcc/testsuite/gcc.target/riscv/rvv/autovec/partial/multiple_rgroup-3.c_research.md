# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/multiple_rgroup-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/multiple_rgroup-3.c` is a compact `riscv/rvv` compile testcase covering multiple register-group partial-vector loops and grouped memory updates. Successful compilation is the main signal that this narrow backend or vectorizer contract still holds.

## Important APIs/data structures
Defined functions: f0, f0_init, f0_golden, f0_check, f1, f1_init, f1_golden, f1_check, f2, f2_init, f2_golden, f2_check, and 4 more. Attributes under test: noinline, noclone, optimize. Builtins or special helper calls: __builtin_abort.

## Control flow
The file contains 16 function definition(s), 16 loop(s), 24 branch site(s), and 0 `return` statement(s). The code shape is intentionally shallow so the targeted vectorizer or backend behavior remains easy to isolate.

## Dependencies
Direct includes: <stdint-gcc.h>. Conditional extra flags: -march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=zvl.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of noinline, noclone, optimize. Builtin expansion is another integration surface for __builtin_abort.

## Risks
Attribute-driven cases can shift when target defaults or attribute-merging rules change, affecting both acceptance and generated code. Builtin-focused tests can go stale if earlier optimization starts folding the source before the backend path being checked is reached.

## Test/build signals
`dg-do` modes: compile. Additional harness gates: 1 directive(s).
