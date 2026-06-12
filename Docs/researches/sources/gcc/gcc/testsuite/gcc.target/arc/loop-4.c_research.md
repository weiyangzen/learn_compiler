# Research: sources/gcc/gcc/testsuite/gcc.target/arc/loop-4.c

## Purpose
This file is an ARC loop or hazard regression. It uses a small loop body to test whether the backend or scheduler preserves the expected branch, hardware loop, or hazard-avoidance sequence.

## Important APIs/data structures
Named functions or wrappers include fn1. Instruction mnemonics referenced by directives include lp_count.

## Control flow
The file keeps control flow minimal: 1 `while` loop(s), assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: assemble, compile. `dg-options`: "-Os -fbranch-count-reg". `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler "lp_count" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
