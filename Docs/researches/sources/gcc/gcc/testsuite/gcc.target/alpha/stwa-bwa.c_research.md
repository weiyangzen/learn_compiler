# Research: sources/gcc/gcc/testsuite/gcc.target/alpha/stwa-bwa.c

## Purpose
This file is a targeted Alpha backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include stwa. Typedef surface includes i. File-scope objects that shape the test include short_a.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is primarily between reduced C expressions, RTL expansion, and Alpha address or arithmetic lowering, with DejaGnu pattern checks serving as the acceptance boundary.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Small PR reproducers are fragile because even a minor middle-end transform can hide or reintroduce the original miscompilation.

## Test/build signals
`dg-do`: compile. `dg-options`: "-mno-bwx -msafe-bwa". Skip/target gating is present through 1 directive(s). `dg-final` checks: 6 directive(s), including { dg-final { scan-assembler-times "\\sldl_l\\s" 1 } }, { dg-final { scan-assembler-times "\\sstl_c\\s" 1 } }, { dg-final { scan-assembler-times "\\szapnot\\s\\\$\[0-9\]+,3,\\\$\[0-9\]+\\s" 1 } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
