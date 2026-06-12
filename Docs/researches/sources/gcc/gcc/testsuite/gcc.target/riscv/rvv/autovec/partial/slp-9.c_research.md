# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-9.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/slp-9.c` is a compile-only `riscv/rvv` regression that pins down partial-vector SLP formation, permutation shaping, and tail-safe execution. The source body is intentionally small so dump or assembly scans can isolate one vectorizer/backend decision.

## Important APIs/data structures
Attributes under test: noinline, noclone. Local macros shaping the testcase: VEC_PERM, TEST_ALL.

## Control flow
The file contains 0 function definition(s), 1 loop(s), 0 branch site(s), and 0 `return` statement(s). The code shape is intentionally shallow so the targeted vectorizer or backend behavior remains easy to isolate.

## Dependencies
Direct includes: <stdint-gcc.h>. Conditional extra flags: -march=rv64gcv -mabi=lp64d -mrvv-vector-bits=scalable -fno-vect-cost-model -fdump-tree-optimized-details. Local macros also shape the testcase: VEC_PERM, TEST_ALL.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of noinline, noclone. DejaGNU's post-compile scan stage is essential because emitted assembly or internal dump structure is the interface being pinned down.

## Risks
Assembler regex assertions are brittle: harmless changes in scheduling, register allocation, or mnemonic spelling can fail the test without changing semantics. Attribute-driven cases can shift when target defaults or attribute-merging rules change, affecting both acceptance and generated code.

## Test/build signals
`dg-do` modes: compile. `dg-final` assertions: 1 total. Additional harness gates: 1 directive(s).
