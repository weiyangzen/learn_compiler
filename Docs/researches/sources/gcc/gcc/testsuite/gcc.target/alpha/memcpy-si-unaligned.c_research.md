# Research: sources/gcc/gcc/testsuite/gcc.target/alpha/memcpy-si-unaligned.c

## Purpose
This file is a targeted Alpha backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include memcpy_aligned_data_si, memcpy_unaligned_dst_si, memcpy_unaligned_src_si, main. File-scope objects that shape the test include aligned_src_si, aligned_dst_si, unaligned_src_si, unaligned_dst_si.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is memcpy_aligned_data_si, memcpy_unaligned_dst_si, memcpy_unaligned_src_si, main.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is primarily between reduced C expressions, RTL expansion, and Alpha address or arithmetic lowering, with DejaGnu pattern checks serving as the acceptance boundary.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Small PR reproducers are fragile because even a minor middle-end transform can hide or reintroduce the original miscompilation.

## Test/build signals
`dg-do`: run. `dg-options`: "". Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
