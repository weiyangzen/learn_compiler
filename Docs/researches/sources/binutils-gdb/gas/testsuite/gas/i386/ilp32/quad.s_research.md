# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/quad.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/quad.s`
Purpose: data-relocation test for `.quad` in x32 mode. Important symbols/config: `.data`, symbol operands `foo`/`bar`, large literal `0x1245677890abcdef`, negative literal `-1`; integration role: verifies 64-bit data emission and relocations in ILP32 object mode; risks/study notes: useful for checking whether symbol-valued `.quad` entries remain 64-bit despite 32-bit pointers at the language level.
