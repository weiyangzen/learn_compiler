# Research: sources/gcc/gcc/testsuite/gcc.target/arc/delay-slot-limm.c

## Purpose
This file is a focused ARC backend regression. Top comment context: We have encountered an issue that a "mov_s.ne" instruction * * with an immediate value was put in the delay slot of a * * branch: * * * * bne.d @.L1 # 33 [c=20 l=4] *branch_insn * * mov_s.ne r0,7 # 35 [c=0 l=6] *movsi_ne/2 * * * * This is not sanctioned and must not happen. The test below * * is a reduced version of the source code leading to the * * problem..

## Important APIs/data structures
Named functions or wrappers include bar, func. Typedef surface includes length. User-defined aggregates mentioned in the file are house. File-scope objects that shape the test include glob. Instruction mnemonics referenced by directives include bne.d.

## Control flow
The file keeps control flow minimal: 1 `for` loop(s), 3 conditional branch(es), assembler scan directives. That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: compile. `dg-options`: "-mcpu=archs -Og". Skip/target gating is present through 1 directive(s). `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler-not "bne.d\.*\n\\s\+mov_s.ne\\s+r\[0-9\]+,7" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
