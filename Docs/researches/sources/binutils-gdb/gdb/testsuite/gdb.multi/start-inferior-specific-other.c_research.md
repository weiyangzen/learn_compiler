# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/start-inferior-specific-other.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/start-inferior-specific-other.c`
Constructor-delayed long-running inferior. `ctor()` sleeps 2 seconds before `main`, and `main` then sleeps 60 to avoid premature exit notifications. Depends on constructor attributes and `sleep`. Study focus is inferior-specific startup sequencing before `main`.
