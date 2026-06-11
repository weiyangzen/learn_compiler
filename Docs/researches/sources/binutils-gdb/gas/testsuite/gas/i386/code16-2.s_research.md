# Research: sources/binutils-gdb/gas/testsuite/gas/i386/code16-2.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/code16-2.s`
Purpose: section and symbol metadata test under `.code16gcc`. It defines two functions in distinct named text sections and uses a `jmp` between them, checking that function typing and relocations survive section splitting in 16-bit GCC mode. Risk: section-relative branch or symbol attributes may be mishandled in non-default code mode.
