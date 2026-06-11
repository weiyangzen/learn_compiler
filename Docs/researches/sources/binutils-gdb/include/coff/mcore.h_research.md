# Research: sources/binutils-gdb/include/coff/mcore.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/coff/mcore.h`
- Purpose and integration: Motorola MCore COFF/PE ABI definitions. It supplies magic numbers, PE defaults, relocation constants, and the MCore relocation record layout.
- Important symbols and risks: `MCOREMAGIC`, `IMAGE_REL_MCORE_*`, `PEMCORE`, and 14-byte `external_reloc`. The content is straightforward, but the guard name `_COFF_MORE_H` looks like a typo/copy artifact, which is a study note when searching for duplicate include issues.
