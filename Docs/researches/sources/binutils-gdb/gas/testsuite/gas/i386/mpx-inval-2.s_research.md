# Research: sources/binutils-gdb/gas/testsuite/gas/i386/mpx-inval-2.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/mpx-inval-2.s`
Purpose: negative MPX addressing/register test across `.code32` and `.code16`. Important symbols/config: labels `mpx32` and `mpx16`, both syntaxes, 16-bit addressing modes like `[bx]`; integration role: ensures MPX instructions reject unsupported 16-bit addressing and operand widths; risks/study notes: mode switches are the main variable, not mnemonic variety.
