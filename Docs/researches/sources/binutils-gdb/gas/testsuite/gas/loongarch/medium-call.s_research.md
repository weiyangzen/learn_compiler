# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/medium-call.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/medium-call.s`
Purpose: tests medium-model call/tail pseudo-ops and their explicit lowered sequences. Important symbols/config: `call36`, `tail36`, `%call36(a)`, `pcaddu18i`, `jirl`, explicit temp/return regs. Dependencies/integration: validates both macro front-end and canonical relocation sequence. Risks/study notes: the comments document the intended temp-register conventions.
