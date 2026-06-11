# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_pr_pr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_pr_pr.s`
Purpose: covers `IF CC` conditional moves among pointer registers only. Symbols/config: four blocks load distinct PREG patterns, toggle `CC`, and verify copy propagation through `P1`-`P5`, `SP`, `FP`. Dependencies/integration: isolates pointer-register conditional move behavior from DREG interactions. Risks/study notes: later moves often consume values already conditionally overwritten, so failures can cascade and obscure the first bad transfer.
