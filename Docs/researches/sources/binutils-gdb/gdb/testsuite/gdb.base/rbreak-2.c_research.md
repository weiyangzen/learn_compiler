# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/rbreak-2.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/rbreak-2.c`
Purpose: second TU for regex-breakpoint (`rbreak`) tests, contributing both a static and global function name. Key symbols: static `foo()` and global `bar()` returning `foo()`. Dependencies/integration: linked with `rbreak.c`, which also defines a static `foo`; the duplicated name across files is likely intentional for regex matching scope. Risks/study notes: same-named static functions in separate TUs are a good stress case for breakpoint enumeration.
