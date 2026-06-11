# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/ending-run.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/ending-run.c`
Purpose: output-producing loop for next-at-end and quit/corefile cleanup bugs. Key symbols/config: `callee(int)` with `-break1-`, `gdb_unbuffer_output()`, looped `printf`, final `-break2-`, heap allocation. Dependencies/integration: includes `unbuffer_output.c`, `stdio`, `malloc`. Risks/study notes: unbuffered/explicit flushing is crucial so GDB sees deterministic output timing.
