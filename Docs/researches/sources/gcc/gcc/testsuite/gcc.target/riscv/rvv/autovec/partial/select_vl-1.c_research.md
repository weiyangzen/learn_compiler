# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/select_vl-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/partial/select_vl-1.c` is a compile-only `riscv/rvv` regression that pins down SELECT_VL insertion for partial-vector loops. The source body is intentionally small so dump or assembly scans can isolate one vectorizer/backend decision.

## Important APIs/data structures
Attributes under test: noipa. Local macros shaping the testcase: TEST_TYPE, TEST_ALL.

## Control flow
The file contains 0 function definition(s), 1 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as \.SELECT_VL, optimized.

## Dependencies
Direct includes: <stdint-gcc.h>. Conditional extra flags: -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model -fno-tree-loop-distribute-patterns -fdump-tree-optimized-details. Local macros also shape the testcase: TEST_TYPE, TEST_ALL.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of noipa. DejaGNU's post-compile scan stage is essential because emitted assembly or internal dump structure is the interface being pinned down.

## Risks
Dump-based expectations depend on optimizer and RTL canonicalization details, so valid internal reshaping can trigger false regressions. Attribute-driven cases can shift when target defaults or attribute-merging rules change, affecting both acceptance and generated code.

## Test/build signals
`dg-do` modes: compile. `dg-final` assertions: 1 total. Representative scan patterns: \.SELECT_VL, optimized. Additional harness gates: 1 directive(s).
