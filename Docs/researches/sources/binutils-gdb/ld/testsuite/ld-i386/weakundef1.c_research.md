# Research: sources/binutils-gdb/ld/testsuite/ld-i386/weakundef1.c

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-i386/weakundef1.c`
Purpose: hidden weak variable `visibility_var_weak`; `main` aborts if its address is non-NULL, else prints `PASS`. It tests that hidden weak undefined data still resolves to null, not a relocatable placeholder.
