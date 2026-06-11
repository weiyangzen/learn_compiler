# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cactrl_iflush_pr.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cactrl_iflush_pr.s`
Purpose: Tests `IFLUSH [P1]` around a branch into `SUBR1`, while preserving preceding DSP computations. Key items: accumulators `A0/A1`, `IFLUSH`, later jump to `SUBR1`, and result checks on `R2`-`R5`; data blocks are present but unused in the visible control flow. Integration role: instruction-cache control and coherence-related behavior coverage. Risks/study notes: comments imply a code-address relocation history; branch + iflush ordering is the main study point.
