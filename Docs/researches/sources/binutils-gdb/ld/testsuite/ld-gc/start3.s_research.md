# Research: sources/binutils-gdb/ld/testsuite/ld-gc/start3.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-gc/start3.s`
Purpose: `_start` references `foo` plus `__start_xx/__stop_xx`; two COMDAT groups each contribute `.text` and `xx`. It tests whether start/stop references keep only the selected group’s `xx` sections.
