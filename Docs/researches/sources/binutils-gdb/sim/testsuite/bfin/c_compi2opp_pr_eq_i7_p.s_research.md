# Research: sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_eq_i7_p.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_eq_i7_p.s`
Purpose: direct assignment of positive imm7 values into pointer registers across the legal positive range. Symbols/config: includes one `R0 = 32` checkpoint among mostly PREG assignments. Dependencies/integration: positive counterpart to the negative pointer-assignment coverage. Risks/study notes: the mixed `R0` write is a small cross-check that immediate decode is consistent across register classes.
