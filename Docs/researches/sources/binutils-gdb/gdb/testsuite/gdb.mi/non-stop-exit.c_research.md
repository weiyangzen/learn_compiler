# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/non-stop-exit.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/non-stop-exit.c`
Multithreaded exit target for non-stop MI testing. Key pieces are `NTHREADS`, `thread_function` printing thread ids, and `main` creating/joining four pthreads. Depends on `pthread` and `stdio`; integration role is validating thread-exit notifications and overall process exit in non-stop mode. Risk is output interleaving, though the logic itself is straightforward.
