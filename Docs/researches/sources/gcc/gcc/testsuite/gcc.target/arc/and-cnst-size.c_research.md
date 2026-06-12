# Research: sources/gcc/gcc/testsuite/gcc.target/arc/and-cnst-size.c

## Purpose
This file is a focused ARC backend regression. Top comment context: Tests to check if and instructions are emitted efficiently..

## Important APIs/data structures
Named functions or wrappers include check_bclr, check_bmskn. Instruction mnemonics referenced by directives include bclr_s, bmskn.

## Control flow
The file keeps control flow minimal: assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: none. `dg-options`: "-Os". `dg-final` checks: 2 directive(s), including { dg-final { scan-assembler "bclr_s" } }, { dg-final { scan-assembler "bmskn" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
