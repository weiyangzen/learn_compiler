# Research: sources/bpftrace/tests/testprogs/uprobe_fork_loop.c

Source group: `group-004701-116c874f99d4`
Grouped report: `Docs/researches/groups/group-004701-116c874f99d4_research.md`

## `sources/bpftrace/tests/testprogs/uprobe_fork_loop.c`
Purpose: infinite loop emitting calls to `uprobeFunction1()` after a `fork()`. Integration role: tests uprobe behavior across forked processes. Risk: both parent and child spin forever until killed.
