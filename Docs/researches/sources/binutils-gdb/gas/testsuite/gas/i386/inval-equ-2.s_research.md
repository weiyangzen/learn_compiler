# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-equ-2.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-equ-2.s`
Purpose: invalid `.set` test assigning memory expressions to symbols, including globals before/after declaration. Important symbols/config: `bar1`..`bar4`, `(%eax+1)`; integration role: negative coverage for illegal absolute-symbol definitions based on relocatable memory syntax; risks/study notes: declaration ordering is part of the test surface.
