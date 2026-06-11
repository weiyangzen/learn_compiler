# Research: sources/binutils-gdb/gdb/features/arm/arm-m-profile-with-fpa.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile-with-fpa.xml`
Purpose: XML source for the M-profile-with-FPA-compat layout. Important symbols/config: comment explicitly says “Slack for unused FPA registers”, `regnum="16"` on first placeholder, `xpsr` at 25. Dependencies/integration: authoritative explanation for the generated padding in the C file. Risks/study: treat unnamed regs as wire-format compatibility artifacts, not missing metadata.
