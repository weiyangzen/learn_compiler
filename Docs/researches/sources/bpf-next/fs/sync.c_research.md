# Research: sources/bpf-next/fs/sync.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sync.c`
- Purpose: high-level sync/fsync implementation and related syscalls.
- Important symbols: `sync_filesystem()` sequences inode writeback, filesystem `->sync_fs`, and block-device flushes; `ksys_sync()` performs whole-system sync over all supers plus `sync_bdevs`; `SYSCALL_DEFINE1(syncfs)` syncs one superblock and reports wb error state with `errseq_check_and_advance`; `vfs_fsync_range()/vfs_fsync()` dispatch to file `->fsync`; `sync_file_range()` validates ranges/flags and drives pagecache write/wait behavior.
- Dependencies: superblock lock `s_umount`, writeback helpers, block-device sync helpers, inode/pagecache APIs, syscall layer, and file ops.
- Integration role: bridges per-file and per-super persistence interfaces to global sync syscalls; filesystems hook in through `super_operations::sync_fs` and `file_operations::fsync`.
- Risks: `sync_file_range()` is not metadata durability; it only manages pagecache data writeback. `sync_filesystem()` assumes caller holds `s_umount` and exits early for read-only supers.
- Study notes: compare the ordering in `ksys_sync()` versus `sync_filesystem()`; the former parallelizes via flusher threads and iterates all supers, while the latter is a single-super correctness path.
