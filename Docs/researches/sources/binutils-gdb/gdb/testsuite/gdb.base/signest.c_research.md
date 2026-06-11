# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/signest.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signest.c`
Purpose: nested/reentrant signal handling test. `bowler()` dereferences volatile `p == NULL`, `keeper()` is installed with `SA_NODEFER` so the same fault can recurse up to three times, then `_exit(0)`; `main` installs handlers for SIGSEGV/SIGBUS and calls `bowler()`. Risk/study note: intentionally stresses recursive signal frames and unwinding.
