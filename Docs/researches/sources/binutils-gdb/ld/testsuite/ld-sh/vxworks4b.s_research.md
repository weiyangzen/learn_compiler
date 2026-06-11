# Research: sources/binutils-gdb/ld/testsuite/ld-sh/vxworks4b.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/vxworks4b.s`
Data-relocation arithmetic test emitting `. + 0xc`, `global + 0x1234`, and `global + 0x1234 - .`. It checks absolute/current-location math and symbol-plus-addend encoding in data. Dependency is an external `global`. Risk/study: the mixed absolute and PC-relative expressions often exercise different relocation classes.
