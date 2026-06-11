# Research: sources/bpf-next/fs/nilfs2/super.c

Source group: `group-003624-7d8232d13751`
Grouped report: `Docs/researches/groups/group-003624-7d8232d13751_research.md`

## `sources/bpf-next/fs/nilfs2/super.c`
- Purpose: module entry/exit, superblock I/O, mount/remount/freeze/unfreeze, root attachment, cache initialization, and top-level filesystem registration.
- Important symbols: cache globals `nilfs_inode_cachep`, `nilfs_transaction_cachep`, `nilfs_segbuf_cachep`, `nilfs_btree_path_cache`; error path `__nilfs_error`; superblock update helpers `nilfs_prepare_super`, `nilfs_commit_super`, `nilfs_cleanup_super`; mount flow `nilfs_fill_super`, `nilfs_get_tree`, `nilfs_reconfigure`.
- Configuration parsing: fs_context options support `errors=`, `barrier`/`nobarrier`, `cp=`, `order=relaxed|strict`, `norecovery`, and `discard`.
- Dependencies: almost all major NILFS subsystems, especially metadata files (`mdt`, `cpfile`, `sufile`, `ifile`, `dat`), segment construction/recovery, export ops, and sysfs.
- Integration role: orchestrates the whole filesystem lifecycle, from loading on-disk state and attaching the current checkpoint/log writer to final cleanup and superblock persistence.
- Risks: superblock redundancy handling is subtle, including fallback between primary/secondary copies and relocation of the second superblock during resize; remount RW reuses or reattaches the log writer and must revalidate feature flags.
- Study notes: NILFS marks the filesystem dirty on mount by clearing `NILFS_VALID_FS`, then restores cleanliness on clean shutdown/freeze; snapshot mounts are handled by attaching a checkpoint root and enforcing read-only use via `cp=` parsing.
