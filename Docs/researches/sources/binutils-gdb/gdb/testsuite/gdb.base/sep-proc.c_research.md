# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/sep-proc.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sep-proc.c`
Purpose: included implementation fragment for separate-source tests. It defines `say_hello()` printing via `printf` but notably does not include `stdio.h` itself, relying on inclusion context from `sep.c`. Risk/study note: that omission is intentional because the file is meant to be textually included.
