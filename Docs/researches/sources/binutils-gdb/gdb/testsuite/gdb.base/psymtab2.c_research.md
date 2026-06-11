# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/psymtab2.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/psymtab2.c`
Purpose: companion TU contributing a global variable for psymtab tests. Key symbols: redundant `extern int zzz;` followed by definition `int zzz = 123;`. Dependencies/integration: meant to exist beside `psymtab1.c` so GDB sees symbols split across objects. Risks/study notes: self-extern + definition pattern is harmless and keeps the symbol visible in debug metadata.
