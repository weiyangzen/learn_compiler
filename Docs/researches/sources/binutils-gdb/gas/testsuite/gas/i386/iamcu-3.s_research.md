# Research: sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-3.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-3.s`
Purpose: counterpart to `iamcu-2.s` without an explicit `.arch` override, exercising plain `nopw (%eax)`. Important symbols/config: just `.text` and one instruction; integration role: baseline acceptance/rejection case for default IAMCU-related mode handling; risks/study notes: compare directly with `iamcu-2.s` to see the effect of `.arch .nop`.
