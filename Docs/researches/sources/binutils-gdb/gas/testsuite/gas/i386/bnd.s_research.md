# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bnd.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bnd.s`
Purpose: minimal Intel-syntax test for MPX bound register references. It checks symbol parsing with `mov eax, bnd0` and register-to-register `bndmov bnd0, bnd0`, followed by alignment. Risk is lexical ambiguity between a symbol name and the architectural `bnd0` register token.
