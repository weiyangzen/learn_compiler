# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/examine-backward.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/examine-backward.c`
Purpose: provides UTF-8/UTF-16/UTF-32 test buffers with preceding null sentinels, plus enough instructions for backward disassembly tests. Key symbols/config: `TestStringsBase`, `TestStringsHBase`, `TestStringsWBase`, pointers skipping sentinel element, simple bubble sort in `main`. Dependencies/integration: no string literals used; raw encoded arrays expose exact memory layout. Risks/study notes: good specimen for backward string scanning because buffers intentionally include multiple terminators and mixed content.
