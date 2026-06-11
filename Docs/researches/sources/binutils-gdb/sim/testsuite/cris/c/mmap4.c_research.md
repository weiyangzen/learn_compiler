# Research: sources/binutils-gdb/sim/testsuite/cris/c/mmap4.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/mmap4.c`
Thin macro wrapper over unavailable `mmap1.c`; it only sets `MMAP_FLAGS` to `MAP_PRIVATE|MAP_DENYWRITE` and marks the test as Linux-only. Study note: this file exists to confirm simulator tolerance of ignored `MAP_DENYWRITE`, but the actual assertions live outside the visible subset.
