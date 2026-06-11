# Research: sources/binutils-gdb/gas/testsuite/gas/mips/macro-warn-1.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/macro-warn-1.s`
Purpose: warning test under `.set noreorder` and `.set nomacro`, mixing PIC pseudos (`.cpload`, `.cpsetup`, `.cprestore`, `.cpreturn`) and `la` in and out of branch delay slots. Important symbols are `early_global`, `late_global`, and `local`; risk is whether forbidden macro expansion is still attempted or only warned depending on symbol visibility timing.
