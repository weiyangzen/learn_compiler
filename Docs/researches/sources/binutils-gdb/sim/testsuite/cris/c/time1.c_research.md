# Research: sources/binutils-gdb/sim/testsuite/cris/c/time1.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/time1.c`
Simulator-time progression test: repeated `gettimeofday` calls must advance by exactly 1000 microseconds per syscall, and `time(NULL)` must match the last `tv_sec`. This is intentionally simulator-specific and would not hold on real hosts.
