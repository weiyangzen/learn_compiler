# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/break-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/break-reverse.c`
Simple call chain `main -> foo -> bar` mutating global `xyz` at marked lines. It exists to verify reverse breakpoints and state restoration across nested calls, with very low behavioral risk.
