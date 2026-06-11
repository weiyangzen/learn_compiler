# Research: sources/binutils-gdb/ld/testsuite/ld-xtensa/coalesce1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-xtensa/coalesce1.s`
Purpose: Xtensa `main` loads immediate `g_name` and calls external `foo`, with `g_name` data object defined locally. Integration role is symbol/literal coalescing or relaxation test. Study note: `movi a6,g_name` is the relocation of interest.
