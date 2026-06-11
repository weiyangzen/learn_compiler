# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_imm3.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_dr_imm3.s`
Purpose: verifies signed compares between DREGs and 3-bit immediates, including positive and negative immediates and boundary-style small values. Symbols/config: uses direct forms like `CC = Rn == 1`, `CC = Rn < -4`, then captures `ASTAT`. Dependencies/integration: regression for immediate-compare decode plus flag-setting behavior. Risks/study notes: good encoding study case because it covers immediate sign interpretation and exact flag words together.
