# Research: sources/bpf-next/fs/ntfs3/ntfs_fs.h

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ntfs3/ntfs_fs.h`
- Purpose: ntfs3 in-core interface header. It defines runtime state (`ntfs_sb_info`, `ntfs_inode`, `mft_inode`, `wnd_bitmap`, `ntfs_index`, `runs_tree`) and declares nearly all cross-file APIs.
- Important symbols/configuration: custom NTFS error numbers (`E_NTFS_*`), mount flags/options (`ntfs_mount_options`), inode flags (`NI_FLAG_*`), allocation options (`ALLOCATE_OPT`), and index/bitmap lock classes. `ntfs_sb_info` is the central mount object holding bitmap state, MFT state, security/reparse/object-id indexes, compression contexts, and mount options.
- Dependencies/integration: includes `ntfs.h`, many Linux VFS/MM/block headers, and prototypes every major subsystem (`attrib.c`, `record.c`, `run.c`, `super.c`, `xattr.c`, etc.), so it is the glue contract for the ntfs3 module.
- Risks and study notes: concurrency is lock-heavy and distributed (`ni_lock`, run `rw_semaphore`s, bitmap locks); `ntfs_inode` uses a union for dir-vs-file state, so interpretation depends on flags/type; inline helpers mutate endian fields and dirty state directly; following `ntfs_sb_info`, `ntfs_inode`, then run/bitmap helpers gives the clearest map of the codebase.
