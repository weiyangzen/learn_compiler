# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_dr_pr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_dr_pr.s`
Purpose: tests `IF !CC` conditional transfers across DREG and PREG classes. Symbols/config: staged `CC = ! CC` points deliberately open and close groups of moves, with final checks across both register classes. Dependencies/integration: complements the `IF CC` cross-class file to complete predicate-coverage for mixed register moves. Risks/study notes: this file is especially sensitive to whether `CC` flips happen before or after the intended instruction group.
