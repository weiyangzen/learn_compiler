# Research: sources/bpf-next/fs/ocfs2/extent_map.h

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/extent_map.h`
- Purpose: declarations for the extent cache and logical-to-physical mapping helpers.
- Important symbols/configuration: defines `struct ocfs2_extent_map_item`, `struct ocfs2_extent_map`, and the hard cache cap `OCFS2_MAX_EXTENT_MAP_ITEMS 3`. Exposes helpers for cluster lookup, fiemap, seek-hole/data, xattr extent lookup, and virtual block IO.
- Dependencies: assumes OCFS2 extent and caching types from broader headers; no standalone include protection beyond its own guard.
- Integration role: consumed by `file.c` and other OCFS2 code that needs extent-aware IO or metadata traversal.
- Risks and study notes: the inline `ocfs2_read_virt_block()` still uses `printk()` on null `bh`, which is a small sign this header exposes low-level, non-abstracted primitives rather than a polished API.
