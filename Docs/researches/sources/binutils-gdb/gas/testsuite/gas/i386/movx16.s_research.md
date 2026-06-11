# Research: sources/binutils-gdb/gas/testsuite/gas/i386/movx16.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/movx16.s`
Purpose: 16-bit wrapper for the large movsx/movzx invalid/alias matrix in `movx32.s`. Important symbols/config: `.code16`, `.include "movx32.s"`; integration role: replays the same corpus under 16-bit mode; risks/study notes: local content is only the mode switch.
