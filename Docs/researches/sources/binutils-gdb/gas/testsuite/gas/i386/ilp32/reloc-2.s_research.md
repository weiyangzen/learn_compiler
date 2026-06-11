# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/reloc-2.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/reloc-2.s`
Purpose: x32 relocation boundary test for large addends on `movabs` and `.quad`. Important symbols/config: `x+0x123456789`; integration role: checks relocation encoding/overflow behavior for ILP32 objects using 64-bit addends; risks/study notes: this is a narrow addend-size stress case, so failures would likely be relocation-class or overflow-diagnostic related.
