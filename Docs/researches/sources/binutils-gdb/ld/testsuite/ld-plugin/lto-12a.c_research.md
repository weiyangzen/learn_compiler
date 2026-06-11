# Research: sources/binutils-gdb/ld/testsuite/ld-plugin/lto-12a.c

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-12a.c`
Uses `malloc`, `__builtin_memcpy`, and checks global `value` stays `-1`; prints `OK`. Purpose is ensuring builtin expansion/optimization does not bind to a user `memcpy` unexpectedly under LTO.
