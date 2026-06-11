# Research: sources/binutils-gdb/gdb/arch/arc.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/arc.h`
- Purpose: ARC shared feature-key struct and API for target-description creation/lookup.
- Important symbols: `arc_isa`, `arc_arch_features`, `hash()`, conditional API split for `GDBSERVER`.
- Dependencies/integration: used as the cache key in `arc.c`.
- Risks: comments mention `reg_size` values 4 and 8, but `arc.c` only handles 4-byte variants in visible code; 8-byte inputs would assert.
- Study notes: simple value-object design with immutable fields and explicit equality.
