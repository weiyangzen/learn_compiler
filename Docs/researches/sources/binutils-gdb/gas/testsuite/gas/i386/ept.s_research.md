# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ept.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ept.s`
Purpose: positive test for virtualization instructions `invept` and `invvpid`. It repeats the same instruction corpus in AT&T and Intel syntax inside a `.rept 2`, then switches to `.code16`, so the file stresses syntax and mode persistence more than opcode variety. Risk is state leakage across syntax/mode changes.
