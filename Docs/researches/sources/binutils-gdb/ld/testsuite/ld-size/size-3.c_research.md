# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-3.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-3.c`
Simple driver checking `bar_size == 10` for another hidden/static symbol variant. Integration relies on whichever companion object defines `bar@SIZE` in the same or another TU. Study note: identical main logic across these tests isolates symbol-binding differences.
