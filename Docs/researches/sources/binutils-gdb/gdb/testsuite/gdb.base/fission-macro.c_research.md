# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/fission-macro.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/fission-macro.c`
Purpose: primary split-DWARF/fission macro source calling externally defined `foo()`. Key symbols/config: macros `FIRST`, `SECOND`, `main` returning `foo()`. Dependencies/integration: linked with `fission-macro-2.c`. Risks/study notes: macro debug info, not runtime logic, is the goal.
