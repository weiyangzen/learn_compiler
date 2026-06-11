# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/continue-all-already-running.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/continue-all-already-running.c`
Purpose: inferior that stays alive long enough to test `continue -a` while already running. Key symbols/config: `sleep(10)`, final breakpoint comment. Dependencies/integration: `unistd`. Risks/study notes: no synchronization; timing-based but simple.
