# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/breakpoint-in-ro-region.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/breakpoint-in-ro-region.c`
Purpose: executable with many identical assignments to `i` so breakpoints can be moved into read-only-mapped code regions and still be reasoned about line by line. The repeated stores provide many nearby candidate locations.
