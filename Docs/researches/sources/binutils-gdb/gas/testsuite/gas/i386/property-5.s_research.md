# Research: sources/binutils-gdb/gas/testsuite/gas/i386/property-5.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/property-5.s`
Purpose: EVEX analogue of `property-4.s`. Important symbols/config: `{evex} vmovaps %xmm0, %xmm0`; integration role: property-note classification for EVEX usage; risks/study notes: explicit EVEX on a simple move isolates encoding-form detection.
