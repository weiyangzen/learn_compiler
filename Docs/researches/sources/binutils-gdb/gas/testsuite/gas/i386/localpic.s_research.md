# Research: sources/binutils-gdb/gas/testsuite/gas/i386/localpic.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/localpic.s`
Purpose: local PIC relocation test using `@GOT` with a local symbol and an absolute equated symbol. Important symbols/config: data symbol `foo`, `bar = 0xfffffff0`; integration role: checks how GOT references behave for local versus absolute symbols; risks/study notes: the absolute `bar` definition is the interesting edge.
