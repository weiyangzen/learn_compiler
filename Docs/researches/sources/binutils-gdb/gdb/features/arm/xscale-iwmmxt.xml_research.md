# Research: sources/binutils-gdb/gdb/features/arm/xscale-iwmmxt.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/xscale-iwmmxt.xml`
Purpose: XML source for XScale iWMMXt state. Important symbols/config: union `iwmmxt_vec64i`, 16 64-bit vector regs, 32-bit control regs in `vector` group. Dependencies/integration: authoritative source for the generated helper. Risks/study: architecture is niche; comments are sparse, so semantics mostly come from conventional register names.
