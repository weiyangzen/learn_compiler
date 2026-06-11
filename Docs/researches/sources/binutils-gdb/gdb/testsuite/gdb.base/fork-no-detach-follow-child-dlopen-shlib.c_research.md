# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/fork-no-detach-follow-child-dlopen-shlib.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/fork-no-detach-follow-child-dlopen-shlib.c`
Purpose: tiny shared library used by fork-follow-child plus `dlopen` test. Key symbols/config: exported `add(int,int)` returning sum. Dependencies/integration: loaded by `fork-no-detach-follow-child-dlopen.c`. Risks/study notes: trivial code isolates loader/fork behavior.
