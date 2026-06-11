# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/dso2dso.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/dso2dso.c`
Purpose: executable that enters the DSO-to-DSO chain. Key symbols/config: `sub1()` call, ignored result. Dependencies/integration: linked with DSO1, which depends on DSO2. Risks/study notes: very small entrypoint to isolate shared-library stepping/loading behavior.
