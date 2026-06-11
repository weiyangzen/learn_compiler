# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/startup-with-shell.c

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/startup-with-shell.c`
Purpose: observe argv as seen by an inferior started via a shell. `main` iterates `argv` and prints `ARG i = ...` using `stdio.h`. Study note: output makes shell quoting/argv transformation visible.
