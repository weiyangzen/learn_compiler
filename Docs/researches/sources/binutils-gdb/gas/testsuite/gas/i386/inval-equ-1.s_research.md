# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-equ-1.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-equ-1.s`
Purpose: invalid symbol-equate test assigning registers to global symbols via `.equ`. Important symbols/config: globals `bar1/bar2`, `.equ ...,%eax`; integration role: ensures symbol-definition machinery rejects register-valued globals in relocatable contexts; risks/study notes: the `mov bar1,%eax` use sites confirm the bad definition is observable in instruction parsing.
