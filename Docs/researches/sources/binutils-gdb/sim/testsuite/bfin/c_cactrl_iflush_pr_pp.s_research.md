# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cactrl_iflush_pr_pp.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cactrl_iflush_pr_pp.s`
Purpose: Variant of the previous test using `IFLUSH [P2++]`. Key items: same DSP setup/result expectations, plus post-increment on the pointer operand. Integration role: validates iflush side effects on address registers as well as cache-control semantics. Risks/study notes: visible `CHECKREG p2` is commented out, so pointer-update verification is incomplete in this snippet.
