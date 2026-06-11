# Research: sources/binutils-gdb/gas/testsuite/gas/i386/nojumps.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/nojumps.s`
Purpose: `.arch i8086,nojumps` test for short-jump range policy and `jumps` re-enabling. Important symbols/config: labels `other`, `early`, `late`, `undef`; integration role: checks assembler behavior when automatic jump expansion/optimization is disabled; risks/study notes: jump distances and external-section targets are the important variables.
