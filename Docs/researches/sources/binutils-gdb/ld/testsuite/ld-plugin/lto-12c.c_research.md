# Research: sources/binutils-gdb/ld/testsuite/ld-plugin/lto-12c.c

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-12c.c`
User-defined `memcpy` that copies bytes and sets `value = 1`. Should not be used when builtin folding is correct. Key risk/study: symbol interposition vs builtin lowering.
