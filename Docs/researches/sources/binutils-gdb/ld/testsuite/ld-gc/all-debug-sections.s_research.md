# Research: sources/binutils-gdb/ld/testsuite/ld-gc/all-debug-sections.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-gc/all-debug-sections.s`
Purpose: live and dead text sections plus corresponding split `.debug_info/.debug_aranges/.debug_line` side sections keyed to each function. It tests whether GC prunes per-function debug contributions associated with discarded code while retaining global debug containers.
