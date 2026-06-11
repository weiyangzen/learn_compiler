# Research: sources/binutils-gdb/gdb/arch/arc.c

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/arc.c`
- Purpose: ARC target-description creation and, in GDB builds, cache lookup keyed by architectural feature set.
- Important symbols: `arc_create_target_description`, `arc_lookup_target_description`, `arc_arch_features_hasher`, static `arc_tdesc_cache`.
- Dependencies/integration: consumes generated ARCv1/ARCv2 feature fragments; architecture name strings must match BFD CPU names.
- Risks: unsupported `(isa, reg_size)` combinations hard-assert; cache key quality depends on `arc_arch_features::hash()` and equality.
- Study notes: code is split by `GDBSERVER` so gdbserver gets direct creation while GDB caches descriptors.
