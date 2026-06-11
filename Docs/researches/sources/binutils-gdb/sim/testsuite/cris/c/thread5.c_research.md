# Research: sources/binutils-gdb/sim/testsuite/cris/c/thread5.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/thread5.c`
Signal/pthread mask interaction test: a worker prints `"abbb"`, main installs `SIGUSR1`, blocks it, self-sends it with `pthread_kill`, later unblocks and requires handler `sigusr1` to run only after `ok` is set. Important globals are `ok` and volatile `done`; role is deferred signal delivery across pthread masks.
