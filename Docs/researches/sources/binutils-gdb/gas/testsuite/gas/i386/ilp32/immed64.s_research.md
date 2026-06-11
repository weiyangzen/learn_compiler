# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/immed64.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/immed64.s`
Purpose: x32 immediate/relocation coverage across calls, arithmetic, shifts, I/O immediates, and `movabs`. Important symbols/config: `.equiv early`, later `.equiv late`, unresolved `xtrn`, width-varied immediate consumers; integration role: validates truncation, relocation class choice, and forward-reference handling under ILP32 on 64-bit ISA; risks/study notes: study which instructions accept symbolic immediates by width and which forms require full 64-bit absolute encoding.
