# Research: sources/binutils-gdb/gas/testsuite/gas/i386/jump16.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/jump16.s`
Purpose: 16-bit/control-transfer variant of `jump.s`, also covering `.code16gcc` vs `.code16` and `iret` spellings. Important symbols/config: externs `xxx`/`yyy`, multiple mode blocks, Intel and AT&T syntax sections; integration role: checks far/near control-transfer syntax under 16-bit encodings and GCC-style 16-bit mode; risks/study notes: `iret/iretw/iretl/iretd` lines are the main mode-specific edge cases.
