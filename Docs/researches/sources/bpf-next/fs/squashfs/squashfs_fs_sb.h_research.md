# Research: sources/bpf-next/fs/squashfs/squashfs_fs_sb.h

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/squashfs_fs_sb.h`
- Purpose: private superblock and cache-entry state.
- Important symbols: `struct squashfs_cache`, `struct squashfs_cache_entry`, `struct squashfs_sb_info`.
- Dependencies: cache/page actor types, decompressor-thread ops, meta-index structs from `squashfs_fs.h`.
- Integration role: all runtime mount state lives here: caches, tables, decompressor selection, mount policy, table offsets, counts, and flags.
- Risks: ownership/lifetime is manual and spread across mount failure paths and `put_super`.
- Study notes: `cache_mapping` is a synthetic inode mapping used only for compressed-block caching in `block.c`.
