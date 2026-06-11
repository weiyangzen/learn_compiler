# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/tls-dlobj-lib.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-dlobj-lib.c`
Purpose: parameterized TLS DSO generator. Using macro `N` plus token-pasting helpers, it defines four `__thread` variables (`tbss` and initialized `tdata`) and paired getter/setter functions `get_tls_libN_var` / `set_tls_libN_var` that switch on `which`. Study note: one source builds many DSOs with distinct TLS symbol names, ideal for loader/TLS visibility tests.
