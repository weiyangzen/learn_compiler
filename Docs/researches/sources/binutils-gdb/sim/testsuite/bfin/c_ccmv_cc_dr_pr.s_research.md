# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_dr_pr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_cc_dr_pr.s`
Purpose: tests `IF CC` conditional moves across DREG and PREG classes in both directions. Symbols/config: initializes `R*`, `P*`, `SP`, `FP`, then alternates `CC` to route values among register classes. Dependencies/integration: important integration test for cross-file register-transfer semantics under conditional execution. Risks/study notes: useful when debugging class-conversion or aliasing bugs; final state depends on multiple earlier successful moves.
