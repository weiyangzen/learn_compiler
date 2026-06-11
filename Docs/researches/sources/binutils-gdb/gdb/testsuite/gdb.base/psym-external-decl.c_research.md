# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/psym-external-decl.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/psym-external-decl.c`
Purpose: consumer side of the external-declaration psymtab test, ensuring GDB handles a symbol declared here but defined elsewhere. Key symbols: `extern int aaa;` and `main()` returning `aaa`. Dependencies/integration: must link with `psym-external-decl-2.c`. Risks/study notes: runtime is trivial; the test is about symbol table merging and lookup across compilation units.
