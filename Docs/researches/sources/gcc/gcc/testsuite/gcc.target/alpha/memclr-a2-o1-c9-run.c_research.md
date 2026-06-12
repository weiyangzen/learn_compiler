# Research: sources/gcc/gcc/testsuite/gcc.target/alpha/memclr-a2-o1-c9-run.c

## Purpose
This file is a targeted Alpha backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include main, memclr_a2_o1_c9. File-scope objects that shape the test include u. Header dependencies visible in the file are "memclr-a2-o1-c9-ptr.c". Project-local include coupling is sources/gcc/gcc/testsuite/gcc.target/alpha/memclr-a2-o1-c9-ptr.c.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is main, memclr_a2_o1_c9.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. It includes "memclr-a2-o1-c9-ptr.c". Local file coupling appears via sources/gcc/gcc/testsuite/gcc.target/alpha/memclr-a2-o1-c9-ptr.c. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is primarily between reduced C expressions, RTL expansion, and Alpha address or arithmetic lowering, with DejaGnu pattern checks serving as the acceptance boundary.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Small PR reproducers are fragile because even a minor middle-end transform can hide or reintroduce the original miscompilation.

## Test/build signals
`dg-do`: run. `dg-options`: "". Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
