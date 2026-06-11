# Research: sources/binutils-gdb/gdb/features/arm/arm-secext.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/arm/arm-secext.xml`
Purpose: XML source for ARM security-extension stack pointers. Important symbols/config: four `data_ptr` registers and comment explaining the split. Dependencies/integration: input to generated C and remote descriptions. Risks/study: small feature, but the secure/non-secure distinction is the reason it exists.
