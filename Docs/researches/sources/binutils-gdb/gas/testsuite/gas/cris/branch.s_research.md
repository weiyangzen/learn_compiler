# Research: sources/binutils-gdb/gas/testsuite/gas/cris/branch.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/branch.s`
Purpose: large CRIS branch relaxation matrix covering 8/16/32-bit encodings, forward/backward targets, and many condition mnemonics. Labels `startm32`, `startm16`, `start`..`start10`, `endp16`, `endp32` plus carefully tuned `.space` expressions create boundary distances. Study note: this is core relaxer coverage; the arithmetic comments document exact size assumptions, so any encoding-size change can invalidate the layout.
