# Research: sources/bpf-next/fs/gfs2/file.c

Source group: `group-003588-c33c1f08bc69`
Grouped report: `Docs/researches/groups/group-003588-c33c1f08bc69_research.md`

## `sources/bpf-next/fs/gfs2/file.c`
- Purpose: VFS file and directory operation layer for GFS2. It binds Linux `file_operations` and `vm_operations_struct` to clustered locking, iomap-based I/O, fsync, mmap faults, fallocate, ioctl, and optional distributed flock/posix locking.
- Important symbols: `gfs2_llseek`, `gfs2_readdir`, `gfs2_file_read_iter`, `gfs2_file_write_iter`, `gfs2_file_direct_read`, `gfs2_file_direct_write`, `gfs2_file_buffered_write`, `gfs2_page_mkwrite`, `gfs2_fsync`, `gfs2_fallocate`, `gfs2_open_common`, `gfs2_release`, `gfs2_fileattr_get/set`, and the exported `gfs2_file_fops*` / `gfs2_dir_fops*`.
- Configuration and flag handling: `fsflag_gfs2flag[]` maps generic FS flags to GFS2 on-disk inode flags; `GFS2_FLAGS_USER_SET` constrains user-settable bits. `CONFIG_COMPAT` enables `gfs2_compat_ioctl`. `CONFIG_GFS2_FS_LOCKING_DLM` adds distributed `.lock`/`.flock` handlers and async lock-capable fops.
- Dependencies: heavily depends on glock APIs (`gfs2_glock_nq*`, `gfs2_holder_*`), inode helpers (`gfs2_seek_data/hole`, `gfs2_set_aops`, `gfs2_set_inode_flags`), iomap allocation paths, quota/rgrp/transaction helpers, log flushing, and DLM posix/flock helpers when enabled.
- Integration role: this is the operational boundary where VFS-visible reads/writes/mmap/fallocate are translated into clustered semantics. It decides lock mode (`SHARED`, `EXCLUSIVE`, `DEFERRED`), when to force writeback or invalidate cache, and how O_DIRECT falls back to buffered writes beyond EOF or after page-fault retries.
- Risks: many paths intentionally disable page faults while holding glocks and then retry after explicit `fault_in_*`; mistakes here would cause lock-order deadlocks or partial-I/O surprises. Direct I/O is explicitly non-atomic across nodes. `page_mkwrite` and fallocate combine quota, reservation, transaction, and folio state handling, so truncation races and reservation accounting are high-risk areas.
- Study notes: compare buffered vs direct write paths, especially how `IOCB_APPEND`, `IOCB_DSYNC`, and `invalidate_mapping_pages()` preserve clustered/O_DIRECT semantics. The lock-heavy flock/posix sections also show how per-file `struct gfs2_file` state is used to bridge VFS locks with glocks.
