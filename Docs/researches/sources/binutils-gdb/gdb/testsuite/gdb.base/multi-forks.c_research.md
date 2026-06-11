# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/multi-forks.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/multi-forks.c`
Forks four times in a loop, stores PIDs in global `pids`, prints `"ready"` and `"done"` with unbuffered output, then exits at a marked line. Integration role is multi-inferior/process-tree handling in GDB. Risk is exponential process creation by design.
