# Research: sources/bpf-next/fs/fuse/backing.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/backing.c`
- **Purpose:** Manages passthrough backing files that allow selected FUSE operations to bypass the daemon and operate directly on kernel `struct file` objects.
- **Important symbols:** `fuse_backing_get` / `fuse_backing_put` refcount `struct fuse_backing`; `fuse_backing_files_init` / `free` manage the per-connection `idr`; `fuse_backing_open` validates an fd, stack depth, and capability before storing a backing file and credentials; `fuse_backing_close` removes an id; `fuse_backing_lookup` resolves ids under RCU.
- **Dependencies/config:** Requires `CONFIG_FUSE_PASSTHROUGH` at call sites, uses `idr`, `prepare_creds`, `fget_raw`/`fput`, superblock stack-depth checks, and `CAP_SYS_ADMIN`.
- **Integration role:** Provides the bookkeeping for userspace-issued `BACKING_OPEN/CLOSE` ioctls handled in `dev.c`.
- **Risks:** Currently admin-only; comments note visibility/lsof limitations. Regular files only; directories reject with `-EISDIR`. Stack-depth loop prevention is critical for layered filesystems.
- **Study notes:** Focus on lifecycle: ioctl -> backing id allocation -> lookup by request handlers elsewhere -> refcounted cleanup.
