# Research: sources/bpf-next/fs/ecryptfs/super.c

Source group: `group-003563-2625d678d197`
Grouped report: `Docs/researches/groups/group-003563-2625d678d197_research.md`

## `sources/bpf-next/fs/ecryptfs/super.c`
- Purpose: superblock/inode object lifecycle for eCryptfs plus statfs and mount-option display.
- Important symbols: inode slab cache `ecryptfs_inode_info_cache`, `ecryptfs_alloc_inode()`, `ecryptfs_destroy_inode()`, `ecryptfs_evict_inode()`, `ecryptfs_show_options()`, and exported `ecryptfs_sops`.
- Dependencies/integration: ties VFS inode creation/destruction to eCryptfs private structures (`crypt_stat`, lower file ref state). `show_options()` walks mount auth-token state and mount flags from `ecryptfs_superblock_to_private()`.
- Risks: `destroy_inode()` asserts `lower_file` is already gone; lifecycle ordering matters. `statfs()` largely delegates to lower fs and then rewrites type/name length, so mismatches or lower-fs absence propagate.
- Study notes: this file is small but central for object ownership: alloc initializes crypto state and mutexes, `evict_inode()` drops page cache and lower inode ref, `destroy_inode()` finally frees crypto-side allocations.
