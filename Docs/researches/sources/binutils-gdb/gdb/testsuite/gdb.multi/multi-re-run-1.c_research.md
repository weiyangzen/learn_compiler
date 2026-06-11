# Research: sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-re-run-1.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-re-run-1.c`
Re-run testcase with globals `re_run_var_1` and thread-local `tls_var`, plus one worker synchronized by `pthread_barrier_t barrier`. Depends on pthreads and TLS support. Integration role is checking re-run state reset across ordinary globals, TLS, and thread creation.
