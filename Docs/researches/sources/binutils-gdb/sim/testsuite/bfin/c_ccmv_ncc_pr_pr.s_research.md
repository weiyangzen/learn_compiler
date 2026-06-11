# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_pr_pr.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccmv_ncc_pr_pr.s`
Purpose: `IF !CC` coverage for pointer-register-only conditional moves. Symbols/config: multiple value sets exercise copy chains within `P1`-`P5`, `SP`, `FP` under alternating false/true `CC`. Dependencies/integration: pointer-side mirror of the non-pointer test above. Risks/study notes: because PREG values are repeatedly reused, this doubles as a small sequencing test for conditional execution ordering.
