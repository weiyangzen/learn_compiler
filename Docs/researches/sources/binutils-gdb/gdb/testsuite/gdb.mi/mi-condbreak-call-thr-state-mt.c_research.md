# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-condbreak-call-thr-state-mt.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-condbreak-call-thr-state-mt.c`
Multithreaded wrapper for conditional-breakpoint call tests, creating background sleeper threads behind a barrier before calling external `test()`. Its role is to run the same core logic as the single-threaded variant but with extra thread-state pressure.
