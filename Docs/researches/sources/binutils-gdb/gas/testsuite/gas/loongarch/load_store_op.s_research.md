# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/load_store_op.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/load_store_op.s`
Purpose: exhaustive load/store and atomic-memory syntax coverage. Important symbols/config: LL/SC, pointer loads/stores, sized loads/stores, indexed forms, prefetch/barriers, AMO families, GT/LE conditional memory ops, and both integer/FP memory instructions. Dependencies/integration: a central parser/encoder matrix for memory-format instructions. Risks/study notes: operand order in AMOs and immediate bounds on offsets are the main study points.
