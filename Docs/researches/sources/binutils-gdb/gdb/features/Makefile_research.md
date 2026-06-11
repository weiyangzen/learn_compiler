# Research: sources/binutils-gdb/gdb/features/Makefile

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/Makefile`
Purpose: regeneration driver for target-description artifacts: `.dat` regformat files and generated `.c` builders from XML descriptions. Important symbols/config: `WHICH`, `XMLTOC`, `FEATURE_XMLFILES`, `TDESC_CFILES`, `FEATURE_CFILES`, target-specific `*-expedite` lists, and `*-feature` flags that mark feature-based descriptions. Dependencies/integration: depends on `xsltproc`, a configured GDB binary (`maint print c-tdesc`), XSL stylesheets, and `move-if-change`; output feeds GDB/GDBserver target description and regformat tables kept in-tree. Risks/study: this is not part of normal builds, so generated files can go stale; regnum/order and expedite metadata are protocol-sensitive, so edits in XML require regeneration and review.
