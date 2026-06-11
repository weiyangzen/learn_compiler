# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/execl.c

Source group: `group-000392-68f528fedd42`
Grouped report: `Docs/researches/groups/group-000392-68f528fedd42_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/execl.c`
Purpose: thread-control-across-`execl` test from a threaded image into a non-threaded image. Important symbols: barrier `threads_started_barrier`, `thread_function`, dynamic construction of `new_image = argv[0] + "1"`, `execl` breakpoint site. Integration role: starts two worker threads before replacing the process image. Risk: assumes sibling executable naming convention and leaks `new_image` by design.
