# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/code_elim1.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/code_elim1.c`
Purpose: generates referenced and unreferenced symbols to test code/data elimination effects on debug info. Key symbols/config: global `my_global_symbol`, referenced static `my_bss_symbol`, unreferenced static `my_static_symbol`, unused locals. Dependencies/integration: no external deps; linker optimization behavior matters. Risks/study notes: reading uninitialized locals is undefined in normal C but acceptable here because runtime result is irrelevant; focus is section/symbol retention.
