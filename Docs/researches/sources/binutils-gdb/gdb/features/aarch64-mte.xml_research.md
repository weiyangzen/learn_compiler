# Research: sources/binutils-gdb/gdb/features/aarch64-mte.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-mte.xml`
Purpose: XML source for AArch64 MTE control register exposure. Important symbols/config: `tag_ctl`, `group="system"`, `save-restore="no"`. Dependencies/integration: feeds generated C and remote feature advertisement. Risks/study: omitting save/restore is deliberate ABI behavior, not decoration.
