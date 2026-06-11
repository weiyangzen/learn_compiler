# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/hidden4.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/hidden4.s`
Purpose: tests absolute `foo@GOTOFF` relocation against weak hidden `foo`. Depends on GOT/GOTOFF relocation support in the linker. Risk/study note: this hits non-PC-relative local-offset materialization for a visibility-special symbol.
