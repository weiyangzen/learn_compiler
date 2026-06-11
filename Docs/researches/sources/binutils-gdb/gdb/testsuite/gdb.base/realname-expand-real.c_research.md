# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/realname-expand-real.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/realname-expand-real.c`
Purpose: separate-object definition of `func()` for tests that expand symlinks/real paths or otherwise distinguish source-file identity. Key symbols: empty `func(void)`. Dependencies/integration: paired with `realname-expand.c`. Risks/study notes: splitting declaration and definition across files is enough for the debugger scenario; function body content is irrelevant.
