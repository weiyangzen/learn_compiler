# Research: sources/binutils-gdb/sim/testsuite/bfin/c_calla_ljump.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_calla_ljump.s`
Purpose: Control-flow regression for `JUMP.L` to and from a subroutine-like label. Key items: `INIT_R_REGS 0`, `JUMP.L SUBR`, `JUMP.L JBACK`, and proof that code after the first jump in `SUBR` is not executed. Integration role: long-jump semantics and branch-target correctness. Risks/study notes: minimal but clear.
