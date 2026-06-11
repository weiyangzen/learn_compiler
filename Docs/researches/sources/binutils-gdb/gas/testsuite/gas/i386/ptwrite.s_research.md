# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ptwrite.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ptwrite.s`
Purpose: positive 32-bit `ptwrite` coverage in AT&T and Intel syntax, with repetition and a `.code16` block inside `.rept`. Important symbols/config: `_start`, `.rept 2`; integration role: validates both register and memory forms plus syntax-state stability; risks/study notes: repetition suggests the harness may inspect listings/disassembly consistency.
