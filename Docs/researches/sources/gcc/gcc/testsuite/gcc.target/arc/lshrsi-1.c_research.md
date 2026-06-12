# Research: sources/gcc/gcc/testsuite/gcc.target/arc/lshrsi-1.c

## Purpose
This file is a focused ARC backend regression. Top comment context: none.

## Important APIs/data structures
Named functions or wrappers include lshr1, lshr2, lshr3, lshr4, lshr5, lshr6, lshr7, lshr8, lshr9, lshr10, lshr11, lshr12, lshr13, lshr14, and 17 more. Instruction mnemonics referenced by directives include lsr_s.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -mcpu=hs". `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler-times "lsr_s\\s+r0,r0" 31 } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
