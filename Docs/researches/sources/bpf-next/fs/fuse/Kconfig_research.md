# Research: sources/bpf-next/fs/fuse/Kconfig

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/Kconfig`
- **Purpose:** Build-time feature selection for FUSE, CUSE, virtio-fs, DAX, passthrough, and io-uring transport.
- **Important symbols/configuration:** `FUSE_FS` is the base tristate; `CUSE` and `VIRTIO_FS` depend on it; `FUSE_DAX` depends on `VIRTIO_FS`, `FS_DAX`, and `DAX`; `FUSE_PASSTHROUGH` selects `FS_STACK`; `FUSE_IO_URING` depends on `IO_URING`.
- **Dependencies/config:** `FUSE_FS` selects `FS_POSIX_ACL` and `FS_IOMAP`; `VIRTIO_FS` selects `VIRTIO`; `FUSE_DAX` selects `INTERVAL_TREE`.
- **Integration role:** Determines which source files in `fs/fuse/Makefile` are built and which runtime code paths exist.
- **Risks:** Several advanced features default to `y`; a kernel build can therefore include sizable optional behavior unless explicitly disabled.
- **Study notes:** Map each config symbol directly to object lists in the Makefile and to `#ifdef CONFIG_FUSE_IO_URING` or similar code paths.
