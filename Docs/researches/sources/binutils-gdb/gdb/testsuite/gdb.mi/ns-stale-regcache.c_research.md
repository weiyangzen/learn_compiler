# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/ns-stale-regcache.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/ns-stale-regcache.c`
Busy-wait style inferior for stale-regcache scenarios in non-stop mode. `volatile int my_number` and the `while (my_number > 0) usleep(1);` loop keep a writable local alive for repeated inspection. Depends on `<unistd.h>`. Study note: volatility prevents optimization-away of the watched state.
