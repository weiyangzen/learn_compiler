# Research: sources/binutils-gdb/gdb/features/arm/arm-m-profile.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile.xml`
Purpose: XML source for ARM M-profile core state. Important symbols/config: basic register set plus `xpsr` at reg 25. Dependencies/integration: feeds the generated C helper and remote descriptions. Risks/study: minimal feature, but `xpsr` regnum is the important non-obvious detail.
