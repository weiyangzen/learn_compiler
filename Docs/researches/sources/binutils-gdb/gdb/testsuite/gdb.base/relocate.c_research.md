# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/relocate.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/relocate.c`
Purpose: relocation/symbol-address test fixture exposing static globals, global globals, functions, and a helper that references statics so they are retained. Key symbols: `static_foo`, `static_bar`, `global_foo`, `global_bar`, `function_foo()`, `function_bar()`, and `hack(int)` returning one of the static addresses. Dependencies/integration: standalone. Risks/study notes: the distinction between static and global storage is central; `hack()` exists purely to keep internal symbols materialized for the debugger.
