# Research: sources/binutils-gdb/gdb/features/arc/v1-core.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arc/v1-core.xml`
Purpose: canonical ARC v1 core register schema. Important symbols/config: general registers, typed pointers, loop counter, read-only aligned `pcl`, and comments documenting omitted extension slots/reserved addresses. Dependencies/integration: source for generated C and target-description exchange. Risks/study: sparse reglist hides gaps in numbering; comments explain protocol compatibility constraints.
