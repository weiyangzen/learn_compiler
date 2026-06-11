# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/macro_op_extreme_abs.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/macro_op_extreme_abs.s`
Purpose: tests “extreme” absolute-address macro forms with explicit temp registers. Important symbols/config: `la.local/global` with two registers, plus `la.pcrel`, `la.got`, and TLS macros. Dependencies/integration: checks overloaded pseudo-op signatures for large absolute model sequences. Risks/study notes: important because these forms expose macro ABI details not seen in the simpler file.
