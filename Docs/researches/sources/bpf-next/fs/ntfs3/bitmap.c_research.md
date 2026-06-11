# Research: sources/bpf-next/fs/ntfs3/bitmap.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs3/bitmap.c`
- Purpose: free-space bitmap manager for `ntfs3`, with both on-disk bitmaps and in-memory free-extent trees.
- Important symbols/config:
  - Internal extent cache node `struct e_node` stored in two rbtrees: by start and by length.
  - Init/teardown: `ntfs3_init_bitmap()`, `ntfs3_exit_bitmap()`, `wnd_init()`, `wnd_close()`, `wnd_rescan()`.
  - Mutation/query: `wnd_set_free()`, `wnd_set_used()`, `wnd_set_used_safe()`, `wnd_is_free()`, `wnd_is_used()`, `wnd_find()`, `wnd_extend()`, `wnd_zone_set()`.
  - Trim/discard: `ntfs_trim_fs()`.
  - Little-endian bitmap ops: `ntfs_bitmap_set_le()`, `ntfs_bitmap_clear_le()`, `ntfs_bitmap_weight_le()`.
- Dependencies/integration:
  - Depends on runlist translation from bitmap VBO to disk LBO, buffer-head I/O, discard support, and `used.bitmap` bookkeeping in `ntfs_sb_info`.
  - Serves as the allocator substrate used by `attrib.c` and other space-management code.
- Risks:
  - The cache can degrade to partially trusted mode via `wnd->uptodated = -1`, forcing mixed tree/bitmap scanning behavior.
  - Maintaining two synchronized rbtrees plus per-window free counts is error-prone.
  - Zone reservation (`zone_bit`/`zone_end`) adds allocator policy state beyond raw bitmap truth.
- Study notes:
  - `wnd_find()` is the main allocator policy function; it combines hints, largest-extent heuristics, bitmap scanning, and optional immediate marking.
  - `wnd_rescan()` explains how the extent trees are rebuilt from disk.
