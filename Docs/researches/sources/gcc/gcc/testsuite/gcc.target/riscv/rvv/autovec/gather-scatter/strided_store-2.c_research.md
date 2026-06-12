# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/strided_store-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/gather-scatter/strided_store-2.c` is a compile-only `riscv/rvv` regression that pins down RISC-V RVV strided-store recognition versus scatter-store fallback. The source body is intentionally small so dump or assembly scans can isolate one vectorizer/backend decision.

## Important APIs/data structures
Attributes under test: noinline, noclone. Local macros shaping the testcase: INDEX8, INDEX16, INDEX32, INDEX64, TEST_LOOP, TEST_TYPE, TEST_ALL.

## Control flow
The file contains 0 function definition(s), 1 loop(s), 0 branch site(s), and 0 `return` statement(s). Observable success is checked externally through scan patterns such as \.MASK_LEN_STRIDED_STORE, optimized, -mrvv-max-lmul=dynamic, -mrvv-max-lmul=m8, and 2 more.

## Dependencies
Direct includes: <stdint-gcc.h>. Primary compiler flags: -march=rv64gcv_zvfh -mabi=lp64d -mrvv-vector-bits=scalable -fno-vect-cost-model -ffast-math -fdump-tree-optimized-details. Local macros also shape the testcase: INDEX8, INDEX16, INDEX32, INDEX64, TEST_LOOP, TEST_TYPE, TEST_ALL.

## Integration points
The main integration point is the GCC testsuite harness, where `dg-do`, option directives, and final scans define how the source is compiled and what counts as success. GCC's attribute parser and target hooks are part of the contract because the testcase depends on stable handling of noinline, noclone. DejaGNU's post-compile scan stage is essential because emitted assembly or internal dump structure is the interface being pinned down.

## Risks
Dump-based expectations depend on optimizer and RTL canonicalization details, so valid internal reshaping can trigger false regressions. Attribute-driven cases can shift when target defaults or attribute-merging rules change, affecting both acceptance and generated code.

## Test/build signals
`dg-do` modes: compile. Key option strings: -march=rv64gcv_zvfh -mabi=lp64d -mrvv-vector-bits=scalable -fno-vect-cost-model -ffast-math -fdump-tree-optimized-details. `dg-final` assertions: 4 total. Representative scan patterns: \.MASK_LEN_STRIDED_STORE, optimized, -mrvv-max-lmul=dynamic, -mrvv-max-lmul=m8, \.SCATTER_STORE, \.MASK_SCATTER_STORE.
