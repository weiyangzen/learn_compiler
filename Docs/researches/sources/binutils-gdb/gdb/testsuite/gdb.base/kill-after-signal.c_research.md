# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/kill-after-signal.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/kill-after-signal.c`
Installs `SIGUSR1` handler `handler` that sleeps 600 seconds and then asserts, then raises the signal in `main`. Integration role is kill behavior while stopped in a signal handler; risk is intentional hang/assert path.
