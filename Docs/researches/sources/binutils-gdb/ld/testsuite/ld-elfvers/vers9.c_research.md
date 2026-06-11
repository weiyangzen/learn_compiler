# Research: sources/binutils-gdb/ld/testsuite/ld-elfvers/vers9.c

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-elfvers/vers9.c`
Purpose: references `old_foo1()` while defining `foo@`, `foo@VERS_1.1`, and `foo@@VERS_1.2`. It proves that a reference to `foo@VERS_1.2` plus a default definition `foo@@VERS_1.2` is not a multiple definition.
