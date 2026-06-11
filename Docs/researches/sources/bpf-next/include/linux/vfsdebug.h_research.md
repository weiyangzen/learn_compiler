# Research: sources/bpf-next/include/linux/vfsdebug.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vfsdebug.h`
Purpose: VFS-specific debug/assert helpers. Important symbols: `dump_inode()`, `VFS_BUG_ON*`, `VFS_WARN*`, inode-aware variants, CONFIG_DEBUG_VFS fallbacks to compile-time validation only. Dependencies: BUG/WARN infrastructure and inode type. Integration role: centralizes VFS assertions and richer inode dumps in debug builds without penalizing production builds. Risks: behavior changes drastically with config; in non-debug builds, side effects inside conditions are invalid because macros collapse to build-time checks. Study notes: inode-aware variants dump inode state before warning/BUG in debug mode.
