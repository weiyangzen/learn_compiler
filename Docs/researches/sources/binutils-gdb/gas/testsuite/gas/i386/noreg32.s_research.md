# Research: sources/binutils-gdb/gas/testsuite/gas/i386/noreg32.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/noreg32.s`
Purpose: 32-bit counterpart to `noreg16.s`. Important symbols/config: macro `pfx`, optional `DATA16`, label `noreg`; integration role: broad parser/encoder regression for implicit-operand instructions in 32-bit mode; risks/study notes: compare with 16/64-bit versions to understand mode-dependent forms.
