# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dso2dso-dso1.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dso2dso-dso1.c`
Purpose: first DSO in a DSO-to-DSO call chain. Key symbols/config: `sub1()` calling `sub2()` then returning `5`, stop comment at cross-DSO call. Dependencies/integration: includes both DSO headers and links against second DSO. Risks/study notes: cross-shared-library call edge is the debugger target.
