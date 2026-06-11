# Research: sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_dr_eq_i7_n.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_dr_eq_i7_n.s`
Purpose: tests direct assignment `Rn = imm7` for negative immediates across the full encodable range down to `-64`. Symbols/config: simple batches of assignments followed by `CHECKREG`, with no stateful interactions. Dependencies/integration: validates immediate sign-extension and load-to-DREG semantics. Risks/study notes: very pure decode test; if this fails, look at immediate formation before execution logic.
