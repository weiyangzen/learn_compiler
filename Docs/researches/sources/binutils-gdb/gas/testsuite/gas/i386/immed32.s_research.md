# Research: sources/binutils-gdb/gas/testsuite/gas/i386/immed32.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/immed32.s`
Purpose: 32-bit immediate-expression acceptance test with early/late local equates and external `xtrn`. Important symbols/config: `.equiv early`, later `.equiv late`, varied consumers (`calll`, `mov`, `add`, shifts, `in*`); integration role: checks forward references and immediate-width handling in pure 32-bit mode; risks/study notes: unlike the 64-bit variants, there is no `movabs`, so the interesting edge is symbolic immediates crossing width-constrained opcodes.
