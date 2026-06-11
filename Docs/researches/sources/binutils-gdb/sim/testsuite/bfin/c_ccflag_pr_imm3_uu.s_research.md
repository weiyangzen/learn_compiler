# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_imm3_uu.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_imm3_uu.s`
Purpose: unsigned pointer-register vs imm3 compare coverage, emphasizing `(IU)` behavior for `P*`, `SP`, and `FP`. Symbols/config: same structure as the signed pointer test but with unsigned modifiers on `<` and `<=`. Dependencies/integration: provides the unsigned half of pointer compare regression coverage. Risks/study notes: because pointer registers are often treated as addresses, this file is a practical oracle for unsigned ordering semantics in the simulator.
