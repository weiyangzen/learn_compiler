# Research: sources/bpf-next/drivers/target/target_core_file.c

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_file.c`
- Purpose: FILEIO backend implementation that exposes a regular file or block-backed file as a target device, including read/write, cache sync, write same, discard, and optional PI sidecar-file handling.
- Important symbols/configuration: `FD_DEV()` casts `se_device`; backend entrypoints are `fd_attach_hba()`, `fd_alloc_device()`, `fd_configure_device()`, `fd_destroy_device()`, and `fd_free_device()`; I/O paths split across `fd_execute_rw_aio()`, `fd_execute_rw_buffered()`, `fd_execute_sync_cache()`, `fd_execute_write_same()`, `fd_execute_unmap()`. Configfs parameters parsed by `fd_set_configfs_dev_params()` are `fd_dev_name=`, `fd_dev_size=`, `fd_buffered_io=1`, and `fd_async_io=1`.
- Dependencies/configuration: uses VFS file APIs (`filp_open`, `vfs_iter_read/write`, `vfs_fsync_range`, `fallocate`), block helpers when the backing inode is `S_ISBLK`, SBC helpers for CDB parsing and DIF verification, and backend registration via `transport_backend_register(&fileio_ops)`.
- Integration role: plugs into the generic backend/HBA framework from `target_core_hba.c` and generic device lifecycle in `target_core_device.c`; from the SCSI layer’s perspective it is an SBC device with configurable caching/unmap behavior.
- Risks: semantics differ sharply between block-backed and plain-file backends. Buffered mode disables `O_DSYNC` and risks acknowledged write loss unless initiators use FUA / SYNCHRONIZE CACHE. Short non-block reads are zero-filled to avoid leaking stale memory after truncation. Async path assumes `read_iter`/`write_iter` support and uses `IOCB_DIRECT`. PI emulation is only for non-block files via an extra `.protection` file.
- Study notes: `fd_get_blocks()` recomputes size from the live inode for block backends; UNMAP uses discard for block devices and hole-punching for regular files; WRITE SAME is implemented by repeating one block-sized SGL entry across `nolb` bvecs; `fd_exec_cmd_ops` is the SBC dispatch table for this backend.
