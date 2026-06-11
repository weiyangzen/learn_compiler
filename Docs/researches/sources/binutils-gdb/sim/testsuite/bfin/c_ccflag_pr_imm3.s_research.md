# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_imm3.s

Source group: `group-000644-5a1863787ef2`
Grouped report: `Docs/researches/groups/group-000644-5a1863787ef2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ccflag_pr_imm3.s`
Purpose: validates predicate/pointer register compares against small immediates for `P1`-`P5`, `SP`, and `FP`. Symbols/config: `INIT_R_REGS 0`, many `imm32` loads into pointer registers, and `ASTAT` snapshots that expect `0x20`-style pointer compare flag patterns rather than DREG-style ones. Dependencies/integration: covers another operand class in the compare/flag subsystem. Risks/study notes: pointer-register compare flags differ visibly from DREG tests, so this file is useful when debugging register-class-specific ASTAT behavior.
