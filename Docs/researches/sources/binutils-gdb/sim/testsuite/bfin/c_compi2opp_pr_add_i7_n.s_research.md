# Research: sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_add_i7_n.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opp_pr_add_i7_n.s`
Purpose: negative imm7 addition sweep for pointer registers `P1`-`P5`, `SP`, and `FP`. Symbols/config: `INIT_P_REGS 0`, pointer arithmetic via `+= -n`, and explicit checks after each batch. Dependencies/integration: pointer-side companion to the DREG immediate-add tests, but without ASTAT validation. Risks/study notes: important for address-generation decode coverage; note `P0` is intentionally absent.
