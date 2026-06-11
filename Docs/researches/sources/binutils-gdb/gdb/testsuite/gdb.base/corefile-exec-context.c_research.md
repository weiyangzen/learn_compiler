# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-exec-context.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/corefile-exec-context.c`
Purpose: bare executable that aborts, used for corefile exec-context tests. Key symbols/config: only `main(argc, argv)` calling `abort()`. Dependencies/integration: standard C `abort`. Risks/study notes: all interesting behavior is in how GDB associates the core with the executable.
