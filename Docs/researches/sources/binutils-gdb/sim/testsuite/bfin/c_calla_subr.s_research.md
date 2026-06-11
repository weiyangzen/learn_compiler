# Research: sources/binutils-gdb/sim/testsuite/bfin/c_calla_subr.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_calla_subr.s`
Purpose: Basic `CALL`/`RTS` regression. Key items: call to `SUBR`, `R1.L = 0x1111` inside, and check that post-`RTS` dead code is not executed. Integration role: subroutine call/return correctness. Risks/study notes: simplest callable-control-flow test in this set.
