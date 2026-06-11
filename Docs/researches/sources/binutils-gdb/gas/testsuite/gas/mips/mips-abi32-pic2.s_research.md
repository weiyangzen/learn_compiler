# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32-pic2.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips-abi32-pic2.s`
Purpose: focused PIC call/restore test for three `.cprestore` offsets (`8`, `32768`, `65536`) and the interaction between restore loads and `jalr $25`. Important configuration is explicit `nop` barriers under `.set noreorder`; risk is placing GP restore instructions into delay slots or mis-materializing large stack offsets.
