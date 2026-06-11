# Research: sources/binutils-gdb/ld/testsuite/ld-elf/retain5lib.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-elf/retain5lib.s`
Purpose: retained function `foo` in archive member contains undefined reference `undefined_sym`. If ld wrongly pulls retained sections from an unused archive member, link should fail; this file detects that.
