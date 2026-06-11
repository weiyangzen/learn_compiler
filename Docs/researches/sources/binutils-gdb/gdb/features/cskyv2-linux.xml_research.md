# Research: sources/binutils-gdb/gdb/features/cskyv2-linux.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/cskyv2-linux.xml`
Purpose: XML source for C-SKY v2 Linux register state. Important symbols/config: same register blocks as the generated C, with vector union `vec128` and explicit regnums for key anchor registers. Dependencies/integration: authoritative schema used for generation and remote advertisement. Risks/study: large mixed register file; use the XML to understand numbering islands and heterogeneous register classes.
