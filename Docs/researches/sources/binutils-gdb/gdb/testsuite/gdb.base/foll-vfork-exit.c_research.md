# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/foll-vfork-exit.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/foll-vfork-exit.c`
Purpose: tests following `vfork` where child exits immediately. Key symbols/config: `pid = vfork()` at `VFORK`, child `_exit(0)`, volatile string locals to preserve frame state. Dependencies/integration: `vfork`, `_exit`. Risks/study notes: pre-vfork statement ensures a `main` breakpoint does not alias the `vfork` line.
