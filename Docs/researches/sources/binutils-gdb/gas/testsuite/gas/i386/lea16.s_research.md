# Research: sources/binutils-gdb/gas/testsuite/gas/i386/lea16.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/lea16.s`
Purpose: 16-bit harness for `lea.s` with macro-wrapped `addr16` behavior and extra boundary displacements. Important symbols/config: `.code16`, macro `addr16`, `.include "lea.s"`; integration role: reuses the generic `lea` matrix under 16-bit defaults; risks/study notes: local additions (`0xffff(%bx)`, `-0xffff(%bx)`) specifically stress displacement range handling.
