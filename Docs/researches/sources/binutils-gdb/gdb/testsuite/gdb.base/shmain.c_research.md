# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/shmain.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shmain.c`
Purpose: main program for shared-library symbol and call tests. It includes `ss.h` and `unbuffer_output.c`, manipulates globals `g`, `eglob`, `s`, calls library functions `shr1`, `shr2`, `structarg`, `pstructarg`, and local helpers `local_structarg`/`mainshr1`; it also writes float global `sg`. Study note: cross-module data/function interactions are the key, especially struct-by-value/pointer calls.
