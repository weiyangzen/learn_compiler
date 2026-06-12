# Research: sources/gcc/gcc/testsuite/gcc.target/alpha/sqrt.c

## Purpose
This file is a targeted Alpha backend regression. Top comment context: glibc bug, https://sourceware.org/ml/libc-alpha/2017-04/msg00256.html When using software completions, we have to prevent assembler to match input and output operands of sqrtt/sqrtf insn. Fixed in glibc 2.26..

## Important APIs/data structures
Named functions or wrappers include sqrt, float64frombits, main.

## Control flow
Control flow is driven by a small runtime oracle: helper functions build or transform vectors, `main` or a test wrapper iterates over results, and any semantic mismatch terminates through `abort()`. The visible callable surface is sqrt, float64frombits, main.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks. Runtime variants rely on libc `abort()` as the failure signal observed by the harness.

## Integration points
Integration is primarily between reduced C expressions, RTL expansion, and Alpha address or arithmetic lowering, with DejaGnu pattern checks serving as the acceptance boundary.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Small PR reproducers are fragile because even a minor middle-end transform can hide or reintroduce the original miscompilation.

## Test/build signals
`dg-do`: run. `dg-options`: "-fno-builtin-sqrt -mieee". Primary signal: the file must compile, run, and avoid `abort()` on the target runtime harness.
