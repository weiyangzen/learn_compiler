# Research: sources/bpf-next/fs/ntfs3/super.c

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ntfs3/super.c`
- Purpose: ntfs3 mount lifecycle and superblock implementation. It parses mount options, reads boot metadata, constructs `ntfs_sb_info`, mounts core metadata files, exposes procfs info, and registers the filesystem.
- Important symbols/functions: `ntfs_fs_parse_param()` and `ntfs_fs_parameters` define mount options; `ntfs_init_from_boot()` validates the NTFS boot sector and builds core geometry plus `sbi->new_rec`; `ntfs_fill_super()` is the main mount sequence; `ntfs_sync_fs()`, `ntfs_put_super()`, `ntfs_statfs()`, `ntfs_discard()` implement runtime superblock behavior; `ntfs_set_shared()` / `ntfs_put_shared()` share upcase tables across mounts.
- Dependencies/integration: ties together VFS `fs_context`, block I/O, inode cache, log replay, security/reparse/object-id init, and metadata files `$Volume`, `$LogFile`, `$MFT`, `$Bitmap`, `$BadClus`, `$AttrDef`, `$UpCase`, root.
- Risks and study notes: mount error handling is long and stateful; alternative-boot fallback can later rewrite the primary boot sector; mount RW is blocked if the journal needs replay or volume is dirty without `force`; global shared-upcase state is capped to eight entries and protected by a spinlock.
