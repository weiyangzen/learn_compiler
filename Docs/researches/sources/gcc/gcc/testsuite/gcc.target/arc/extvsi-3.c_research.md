# Research: sources/gcc/gcc/testsuite/gcc.target/arc/extvsi-3.c

## Purpose
This file is a focused ARC backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include foo. User-defined aggregates mentioned in the file are S. Instruction mnemonics referenced by directives include and, xor, sub.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -mcpu=em". Skip/target gating is present through 1 directive(s). `dg-final` checks: 3 directive(s), including { dg-final { scan-assembler "and\\s+r0,r1,31" } }, { dg-final { scan-assembler "xor\\s+r0,r0,16" } }, { dg-final { scan-assembler "sub\\s+r0,r0,16" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
