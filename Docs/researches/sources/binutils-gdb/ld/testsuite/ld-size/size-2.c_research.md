# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-2.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-2.c`
Runtime driver for hidden TLS `bar@SIZE`. It calls `get_bar`, checks `bar_size == 10`, and validates data writeback. Integration combines TLS runtime access with size relocation. Risk/study: same pattern as `size-10a.c`, but with hidden visibility supplied by companions.
