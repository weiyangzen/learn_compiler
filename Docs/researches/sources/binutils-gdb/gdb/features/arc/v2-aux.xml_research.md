# Research: sources/binutils-gdb/gdb/features/arc/v2-aux.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arc/v2-aux.xml`
Purpose: XML source for ARC v2 auxiliary register state. Important symbols/config: `status32_type` with v2-only bits `DZ/SC/ES/RB/AD/US/IE`. Dependencies/integration: feeds the generated C helper and remote feature schema. Risks/study: version skew here would show up as wrong flag names or widths in register views.
