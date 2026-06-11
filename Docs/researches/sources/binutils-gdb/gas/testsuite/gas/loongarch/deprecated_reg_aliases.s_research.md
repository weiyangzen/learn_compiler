# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/deprecated_reg_aliases.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/deprecated_reg_aliases.s`
Purpose: tests older register aliases still accepted by GAS. Important symbols/config: `$v1`, `$fv*`, `$fa0`, `$x`, `$a1`. Dependencies/integration: validates register-name compatibility tables across GPR/FPR namespaces. Risks/study notes: useful for ABI-compat parsing only; not a semantic execution test.
