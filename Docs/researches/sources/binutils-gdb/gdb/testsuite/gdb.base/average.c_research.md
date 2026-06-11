# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/average.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/average.c`
Purpose: simple buggy average calculator used for debugging demonstrations. Important symbol is external `sum`, and the visible bug is `num_elements = high - low` instead of inclusive length; study note is that this makes it a good stepping/inspection target.
