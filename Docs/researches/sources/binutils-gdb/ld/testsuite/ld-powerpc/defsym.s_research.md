# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/defsym.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/defsym.s`
Calls `foo` and `bar`, defines ELFv2-style `foo`, and stores pointers to both in data. Purpose is interaction with linker `--defsym` or undefined `bar` while keeping function/data relocations together.
