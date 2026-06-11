# Research: sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_dr_add_i7_n.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_compi2opd_dr_add_i7_n.s`
Purpose: boundary sweep for `Rn += imm7` with negative immediates from `0`/`-1` down to `-64`. Symbols/config: `INIT_R_REGS 0`, then monotonically accumulating updates with exact expected wraparound values. Dependencies/integration: good decode-range test for signed 7-bit immediate addition on DREGs. Risks/study notes: it validates range coverage but not flags; combine with the flags files for full semantics.
