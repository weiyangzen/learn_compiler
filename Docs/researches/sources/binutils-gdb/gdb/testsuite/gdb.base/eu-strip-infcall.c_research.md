# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/eu-strip-infcall.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/eu-strip-infcall.c`
Purpose: small indirect-call program for stripped-binary inferior-call tests. Key symbols/config: `func()`, `callfunc(int (*)(void))`, `main` calling through function pointer. Dependencies/integration: none. Risks/study notes: indirect call and simple return values make it easy to validate debugger-invoked calls even with stripped symbols.
