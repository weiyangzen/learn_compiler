# Research: sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_eq_i7_n.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_eq_i7_n.s`
Purpose: direct assignment of negative imm7 values into pointer registers and `R0`, spanning down to `-64`. Symbols/config: simple `Pn = -k` batches, with `R0` included as a control/reference in the first slot. Dependencies/integration: checks immediate sign-extension for pointer assignment forms. Risks/study notes: because values are written, not added, this cleanly isolates immediate decode from prior register state.
