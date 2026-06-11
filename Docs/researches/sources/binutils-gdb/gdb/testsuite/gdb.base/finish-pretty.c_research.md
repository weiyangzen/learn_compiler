# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/finish-pretty.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/finish-pretty.c`
Purpose: tests `finish` and pretty printing of returned structs. Key symbols/config: `struct s`, `foo()` returning aggregate `{1,2}`, `main` assigning to `v`. Dependencies/integration: none. Risks/study notes: aggregate return ABI is the interesting part.
