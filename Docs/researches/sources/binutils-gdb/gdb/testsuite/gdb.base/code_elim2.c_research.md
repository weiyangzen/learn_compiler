# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/code_elim2.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/code_elim2.c`
Purpose: companion elimination test where statics are referenced and therefore should survive. Key symbols/config: `my_global_symbol`, `my_static_symbol`, `my_global_func()`. Dependencies/integration: single-TU symbol visibility/optimization case. Risks/study notes: no debugger markers; inspect generated symbols/sections rather than runtime.
