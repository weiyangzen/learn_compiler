# Research: sources/binutils-gdb/gdb/features/arm/arm-core.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-core.xml`
Purpose: canonical XML for ARM core register state. Important symbols/config: integer registers, pointer typing for `sp`/`pc`, comment explaining why `cpsr` is reg 25. Dependencies/integration: source for generated C and remote tdesc exchange. Risks/study: historical packet compatibility, not architectural purity, drives numbering.
