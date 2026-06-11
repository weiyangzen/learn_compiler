# Research: sources/bpf-next/drivers/base/devtmpfs.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/devtmpfs.c`
- Purpose: implements kernel-managed `devtmpfs`, including background creation/removal of device nodes for driver-core devices and optional auto-mounting on `/dev`.
- Important symbols: `devtmpfs_init()`, `devtmpfs_mount()`, request queue `struct req`, `devtmpfs_create_node()`, `devtmpfs_delete_node()`, worker loop `devtmpfs_work_loop()`, and filesystem types `internal_fs_type` / `dev_fs_type`.
- Configuration/boot knobs: `CONFIG_DEVTMPFS_SAFE` changes mount flags; `CONFIG_TMPFS` selects tmpfs vs ramfs backing; `devtmpfs.mount=` kernel param overrides auto-mount.
- Dependencies: VFS helpers (`vfs_mkdir`, `vfs_mknod`, `vfs_unlink`, `vfs_rmdir`), mount API, kthread setup, device core `device_get_devnode()`, and `is_blockdev(dev)` for node type.
- Integration role: `driver_init()` initializes this early; later device registration paths can ask it to materialize `/dev` nodes without userspace doing the creation.
- Risks / study notes: deletion is conservative and only removes inodes/directories marked as kernel-created (`i_private == &thread`); requests are serialized through one kernel thread and completion objects; `devtmpfs_configure_context()` mirrors backing fs context ops so reconfigure/mount behavior follows the underlying tmpfs/ramfs implementation.
