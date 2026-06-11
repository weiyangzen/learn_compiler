# Research: sources/bpf-next/fs/overlayfs/readdir.c

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/overlayfs/readdir.c`
Purpose: merged directory iteration, readdir caching, whiteout/xwhiteout filtering, and inode-number translation for overlay directories.

- Important symbols:
  - `struct ovl_cache_entry` stores a merged dir entry plus canonicalized comparison name, real/remapped inode numbers, whiteout markers, and rb/list links.
  - `struct ovl_dir_cache` caches a full merged directory listing with version-based invalidation.
  - `ovl_fill_merge()`, `ovl_dir_read_merged()`, `ovl_cache_get()` build and cache merged results across upper/lower layers.
  - `ovl_casefold()` and rb-tree comparison logic deduplicate entries under casefolded layers.
  - `ovl_cache_update()` resolves delayed `d_ino` values, detects stale/xwhiteout entries, and remaps lower inode numbers via xino/fsid policy.
  - `ovl_iterate()`, `ovl_iterate_merged()`, `ovl_iterate_real()` choose between merged iteration and direct real-dir passthrough.
  - Maintenance helpers: `ovl_check_empty_dir()`, `ovl_cleanup_whiteouts()`, `ovl_check_d_type_supported()`, `ovl_workdir_cleanup()`, `ovl_indexdir_cleanup()`.
- Dependencies:
  - Uses `ovl_path_next()`, `ovl_path_type()`, `ovl_dentry_upper()`, `ovl_layer_lower()`, `ovl_is_whiteout()`, xattr helpers, cleanup helpers, and versioning from `util.c`/`namei.c`.
  - Relies on kernel rbtree/list primitives and `iterate_dir()`.
- Integration role:
  - Provides the merged directory view userspace sees and also powers mount-time cleanup of work/index directories.
- Risks:
  - Correctness depends on cache versioning (`ovl_inode_version_get()`), whiteout recognition, and xino remapping.
  - Casefold deduplication introduces alternate comparison names and ownership of temporary folded buffers.
  - Workdir/index cleanup is destructive; verification paths must distinguish stale/orphan/incompatible entries accurately.
- Study notes:
  - Separate “merged directory cache” from “impure upper-only cache”; they serve different paths.
  - `ovl_cache_update()` is key for understanding why readdir inode numbers can differ from underlying real inodes.
  - The last layer is treated specially to keep offsets more stable.
