# Research: sources/bpf-next/fs/affs/super.c

Source group: `group-003523-d999f4793834`
Grouped report: `Docs/researches/groups/group-003523-d999f4793834_research.md`

## `sources/bpf-next/fs/affs/super.c`
Purpose: mount/remount, filesystem-type registration, superblock commit/sync, inode-cache lifecycle, option parsing, and root-block/FS-type discovery for AFFS. Key symbols: `struct affs_context`, `affs_param_spec`, `affs_fill_super()`, `affs_reconfigure()`, `affs_commit_super()`, `affs_mark_sb_dirty()`, `affs_kill_sb()`.
Dependencies: block-device mount APIs, bitmap init/free, root inode loading, delayed work for root-block flushing, and option flags from `affs.h`. Integration role: bootstraps all AFFS runtime state and maps DOS/MUFS signature variants to behavior flags such as `SF_INTL` and `SF_OFS`.
Risks: mount probing iterates block sizes/root locations heuristically; several failure paths return after allocating `s_fs_info`, so cleanup relies on kill/free paths. Study notes: `affs_mark_sb_dirty()` batches root-block timestamp/checksum updates on `system_long_wq`; remount only preserves a subset of historical options.
