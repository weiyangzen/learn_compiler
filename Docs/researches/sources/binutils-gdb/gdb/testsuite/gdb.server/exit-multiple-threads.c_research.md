# Research: sources/binutils-gdb/gdb/testsuite/gdb.server/exit-multiple-threads.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.server/exit-multiple-threads.c`
Complex pthread test for remote exit/signal handling with many threads, a shared `counter`, mutex-protected helpers, and two compile-time modes: `DO_EXIT_TEST` and `DO_SIGNAL_TEST`. Important symbols are `breakpt`, `thread_worker_*`, and `global_pid`; risk is deliberate long waits and mode-dependent behavior controlled entirely by build defines.
