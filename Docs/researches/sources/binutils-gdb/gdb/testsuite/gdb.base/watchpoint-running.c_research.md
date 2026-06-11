# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-running.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-running.c`
Long-running loop increments `uint64_t global_var` after `usleep(MS_USLEEP)`, timing out after 30 seconds. Constants `MS_USLEEP` and `INCREMENTS_PER_SEC` encode assumptions used by the harness to arm or inspect a watchpoint while the inferior keeps running. Dependencies are `unistd.h` and `stdint.h`; risk is timing drift on slow or loaded systems.
