# Research: sources/gcc/gcc/testsuite/gcc.target/arc/cmem-7.c

## Purpose
This file checks ARC compact-memory addressing for objects placed in `.cmem`. It keeps the source expression small so GCC's section-aware addressing and load/store selection remain easy to audit.

## Important APIs/data structures
Named functions or wrappers include other_func, some_function, section. User-defined aggregates mentioned in the file are some_struct. Instruction mnemonics referenced by directives include xldb, xstb.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between section placement, aliasing/addressing analysis, and ARC compact-memory load/store lowering. The final assembly pattern shows whether the section-qualified object was recognized correctly.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. Section-sensitive address formation is the main hazard; a fallback to ordinary memory sequences would defeat the compact-memory guarantee.

## Test/build signals
`dg-do`: compile. `dg-options`: "-mcpu=nps400 -mcmem". Skip/target gating is present through 1 directive(s). `dg-final` checks: 4 directive(s), including { dg-final { scan-assembler "xldb\\s+\[^\n\]*@ss" } }, { dg-final { scan-assembler "xstb\\s+\[^\n\]*@ss" } }, { dg-final { scan-assembler-not "xldb\\s+\[^\n\]*@tt" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
