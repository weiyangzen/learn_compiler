# Research: sources/gcc/gcc/testsuite/gcc.target/arc/loop-3.c

## Purpose
This file is an ARC loop or hazard regression. It uses a small loop body to test whether the backend or scheduler preserves the expected branch, hardware loop, or hazard-avoidance sequence.

## Important APIs/data structures
Named functions or wrappers include fn2, fn1. File-scope objects that shape the test include d. Instruction mnemonics referenced by directives include bne., add.eq.

## Control flow
The file keeps control flow minimal: 2 `for` loop(s), 1 conditional branch(es), assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: assemble, compile. `dg-options`: "-O2 -mno-sdata". `dg-final` checks: 2 directive(s), including { dg-final { scan-assembler "bne.*\\.L2" } }, { dg-final { scan-assembler-not "add.eq" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
