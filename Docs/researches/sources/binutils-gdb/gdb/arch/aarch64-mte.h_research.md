# Research: sources/binutils-gdb/gdb/arch/aarch64-mte.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/aarch64-mte.h`
- Purpose: generic MTE constants and function declarations.
- Important symbols: `AARCH64_MTE_GRANULE_SIZE`, `AARCH64_MTE_TAG_BIT_SIZE`, `AARCH64_MTE_LOGICAL_TAG_START_BIT`, `AARCH64_MTE_LOGICAL_MAX_VALUE`.
- Dependencies/integration: shared by generic and Linux-specific MTE helpers.
- Risks: constants encode architectural assumptions directly.
- Study notes: useful as the semantic baseline for the MTE-related helpers in this group.
