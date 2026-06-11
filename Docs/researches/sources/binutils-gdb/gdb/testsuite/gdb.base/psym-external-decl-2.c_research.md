# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/psym-external-decl-2.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/psym-external-decl-2.c`
Purpose: data-only TU defining `aaa` for partial-symbol/external-declaration tests. Key symbols: global `int aaa = 33;`. Dependencies/integration: paired with `psym-external-decl.c`, which references the symbol via `extern`. Risks/study notes: value-bearing definition makes debugger verification straightforward.
