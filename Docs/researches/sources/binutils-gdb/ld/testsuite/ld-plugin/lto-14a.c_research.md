# Research: sources/binutils-gdb/ld/testsuite/ld-plugin/lto-14a.c

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-14a.c`
`main` calls `foo`, then checks global `i == 0x1234` and prints `PASS`. Purpose is cross-TU constant-return propagation under LTO.
