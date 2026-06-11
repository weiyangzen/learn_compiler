# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/i387-stack-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i387-stack-reverse.c`
Focused x87 stack-fill test that pushes constants until `st0`-`st7` are populated after an explicit emptying phase. The study point is exact FPU stack reconstruction during reverse execution; there is almost no ordinary C logic.
