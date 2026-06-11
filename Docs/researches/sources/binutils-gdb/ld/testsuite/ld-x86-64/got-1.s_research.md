# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/got-1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/got-1.s`
Purpose: simple GOT/PLT relocation test: indirect call via `foo@GOTPCREL` and tail jump via `bar@PLT`. Depends on external `foo` and `bar` and on PLT/GOT entry generation. Risk/study note: this distinguishes GOT-indirect call resolution from classic PLT call emission.
