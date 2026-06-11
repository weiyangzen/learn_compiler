# Research: sources/binutils-gdb/gdb/testsuite/gdb.reverse/singlejmp-reverse.c

Source group: `group-000391-13db60c62c44`
Grouped report: `Docs/researches/groups/group-000391-13db60c62c44_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/singlejmp-reverse.c`
Source driver for the single-jump reverse test: `f` tail-jumps into `g`, then `main` calls external `nodebug` between writes to volatile `v`. The combination of tail call plus no-debug callee is the important integration scenario.
