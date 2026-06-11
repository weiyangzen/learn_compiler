# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/foll-fork-syscall.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/foll-fork-syscall.c`
Purpose: combines `fork` follow behavior with an extra syscall (`chdir`) and exit-site breakpoint. Key symbols/config: local `pid`, `x`, child/parent `printf`, `++x` exit breakpoint marker. Dependencies/integration: `fork`, `chdir`, `stdio`, `unistd`. Risks/study notes: prints differentiate parent/child; extra syscall gives catchpoint interaction after fork.
