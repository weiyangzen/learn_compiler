# Research: sources/binutils-gdb/include/elf/spu.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/spu.h`
- Purpose: SPU relocation enum plus SPU-specific program-header extensions and plugin-note naming constants.
- Important symbols: `PF_OVERLAY` marks overlay PT_LOAD segments; `PT_SPU_INFO`, `SPU_PLUGIN_NAME`, and `.note.spu_name` define extra metadata channels.
- Risks/study notes: The comment says `elf32-spu.c` depends on relocation numbers being consecutive, so ordinal continuity matters here. Overlay semantics are encoded at the program-header level, not just via sections.
