# Research: sources/gcc/gcc/testsuite/gcc.target/alpha/asm-1.c

## Purpose
This file is a targeted Alpha backend regression. Top comment context: Asm operands that are given as hard registers must keep the same hard register all the way through compilation. Example derived from glibc source..

## Important APIs/data structures
Named functions or wrappers include xstat_conv, __errno_location, __fxstat. User-defined aggregates mentioned in the file are stat, kernel_stat. Instruction mnemonics referenced by directives include callsys1, callsys2.

## Control flow
The file keeps control flow minimal: 4 conditional branch(es), assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is primarily between reduced C expressions, RTL expansion, and Alpha address or arithmetic lowering, with DejaGnu pattern checks serving as the acceptance boundary.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Small PR reproducers are fragile because even a minor middle-end transform can hide or reintroduce the original miscompilation.

## Test/build signals
`dg-do`: compile. `dg-options`: "-frename-registers -fcprop-registers". `dg-final` checks: 2 directive(s), including { dg-final { scan-assembler "callsys1 .0 .19 .0 .16 .17" } }, { dg-final { scan-assembler "callsys2 .0 .19 .0 .16 .17" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
