# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/consecutive.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/consecutive.c`
Purpose: tests breakpoints on consecutive instructions/lines within a compact function. Key symbols/config: global array `a`, `foo()` returning sum expression on one source line. Dependencies/integration: none. Risks/study notes: comment explicitly assumes first line of `foo` compiles to multiple instructions.
