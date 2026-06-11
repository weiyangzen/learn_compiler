# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/non-stop.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/non-stop.c`
Core non-stop debugging workload with looping worker threads and a controllable early exit for thread 0. Important symbols are global `exit_first_thread`, empty marker `break_at_me`, `worker` with `sleep` retry logic to survive GDB’s hidden-thread-library breakpoints, and `create_thread`. Depends on `pthread`, `sleep`, `malloc`, and `perror/exit`. Study note: this is intentionally designed around debugger interference with syscalls and thread scheduling.
