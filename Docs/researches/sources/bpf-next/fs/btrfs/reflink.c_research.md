# Research: sources/bpf-next/fs/btrfs/reflink.c

Source group: `group-003540-c63478bc0efb`
Grouped report: `Docs/researches/groups/group-003540-c63478bc0efb_research.md`

## `sources/bpf-next/fs/btrfs/reflink.c`
- Purpose: implements reflink/clone and dedupe (`remap_file_range`) for Btrfs, including inline extent handling, extent sharing, metadata updates, page-cache invalidation, and sync semantics.
- Important symbols/configuration: `BTRFS_MAX_DEDUPE_LEN` chunks dedupe work to 16 MiB. `btrfs_clone()` is the core range walker/rewriter. `clone_copy_inline_extent()` and `copy_inline_to_page()` handle the special inline-extent cases that cannot always be shared by metadata-only replacement.
- Main flows: `btrfs_remap_file_range()` locks source/destination inodes and mmap semaphores, calls `btrfs_remap_file_range_prep()` to flush/wait ordered extents and validate constraints, then dispatches to `btrfs_extent_same()` for dedupe or `btrfs_clone_files()` for reflink. `btrfs_clone()` iterates source extent items, trims overlaps to the requested range, and either calls `btrfs_replace_file_extents()` for regular/prealloc extents or copies/installs inline extents.
- Dependencies: VFS remap helpers, Btrfs transactions, extent locking, ordered extent writeback, compression/decompression, delalloc reservation, inode update helpers, and fsync (`btrfs_sync_file`) for `O_SYNC`/`O_DSYNC`/`S_SYNC`.
- Integration role: this is the filesystem-specific backend behind clone/dedupe syscalls for Btrfs. It coordinates with checksum logging (`last_reflink_trans`), NO_HOLES behavior, send/dedupe exclusion on roots, and page-cache coherency after clone.
- Risks: inline extent handling is deadlock-sensitive and the comments explain several lock/writeback/transaction ordering hazards. Correctness depends on flushing NOCOW buffered writes before sharing extents, updating `i_size` early in some inline-copy cases, and invalidating page cache only after ordered extents complete.
- Study notes: the source-range walk is resilient to races with ordered extent completion by rechecking offsets and allowing repeated searches. The code distinguishes logical clone length `olen` from block-aligned `olen_aligned` so file size does not get spuriously rounded up.
