# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/catch-follow-exec.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/catch-follow-exec.c`
Purpose: exec-follow testcase that replaces itself with `/bin/ls` via `execve`. Important config is the hardcoded `exec_args`; the study point is process-image transition, not normal program execution.
