# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/macro_op_extreme_pc.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/macro_op_extreme_pc.s`
Purpose: extreme PC-relative macro-expansion test. Important symbols/config: two-register `la.pcrel`, `la.got`, and IE/LD/GD TLS variants using explicit temp regs. Dependencies/integration: validates alternate pseudo-op lowering for large PC-relative models. Risks/study notes: the extra temp register parameter is the whole differentiator.
