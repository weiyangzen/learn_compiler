# Research: sources/binutils-gdb/gas/testsuite/gas/i386/movdir.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/movdir.s`
Purpose: positive 32-bit MOVDIRI/MOVDIR64B coverage. Important symbols/config: `_start`, `%ecx`/`%si`/`%cx`, symbol/immediate DS forms, Intel mirror with explicit `dword ptr`; integration role: validates parser and operand constraints for these instructions in 32-bit mode; risks/study notes: note the 16-bit destination register cases for `movdir64b`, which are unusual and likely intentional.
