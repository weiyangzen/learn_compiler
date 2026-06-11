# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_pr_uu.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_pr_uu.s`
Purpose: unsigned variant of pointer-register vs pointer-register compares, focusing on `<` and `<= (IU)` semantics. Symbols/config: equality is mostly omitted; the file is centered on unsigned ordering results and compact expected `ASTAT` values. Dependencies/integration: complements the signed PR/PR test and helps isolate compare-mode bugs. Risks/study notes: some checks reference registers not freshly written in the immediate preceding lines, so state carryover is part of the test contract.
