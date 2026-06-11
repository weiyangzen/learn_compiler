# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/tls-nothreads.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-nothreads.c`
Purpose: single-thread TLS baseline test. It defines three zero-initialized `tbss` TLS vars, three initialized `tdata` TLS vars, writes them to new values in `main`, and feeds them through `use_it` to keep them live. Study note: this isolates TLS variable handling from multithreading complexity.
