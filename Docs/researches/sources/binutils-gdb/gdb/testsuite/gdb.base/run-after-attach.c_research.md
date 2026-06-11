# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/run-after-attach.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/run-after-attach.c`
Purpose: simple long-running inferior for attach/run sequencing tests. `main` just `sleep(600)` then returns, depending on `unistd.h`. Study note: long sleep gives GDB a stable attach window with no extra program noise.
