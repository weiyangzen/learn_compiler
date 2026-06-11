# Research: sources/binutils-gdb/ld/testsuite/ld-undefined/undefined.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-undefined/undefined.c`
C-level undefined-symbol test. Function `function()` calls undeclared external `this_function_is_not_defined()`, forcing an unresolved reference at link time. Integration is basic linker diagnostics for undefined functions from compiled C rather than assembly. Study note: no fallback or weak semantics are involved.
