# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/run-with-two-mi-uis.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/run-with-two-mi-uis.c`
Minimal long-running inferior for tests with two MI UIs attached. `main` just sleeps for `1234` seconds. Depends on `<unistd.h>`. Study note: no explicit return is fine in C but the point is merely to remain alive.
