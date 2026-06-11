# Research: sources/binutils-gdb/ld/testsuite/ld-linkonce/zeroeh_y.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-linkonce/zeroeh_y.s`
Purpose: library object defines linkonce `fn2` and alternate `fn`, with `.gcc_except_table` and `.eh_frame` entries referencing both. Critical study point is the comment: references to a discarded linkonce function in EH tables must become zeroed, not stale.
