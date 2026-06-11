# Research: sources/bpf-next/fs/ioctl.c

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/ioctl.c`
- Purpose: generic VFS ioctl dispatcher plus implementations of common filesystem ioctls and compat handling.
- Important symbols: `do_vfs_ioctl` is the central switch for generic commands; `vfs_ioctl` falls through to filesystem `->unlocked_ioctl`; helpers include `ioctl_fibmap`, `ioctl_fiemap`, `ioctl_file_clone`, `ioctl_preallocate`, `ioctl_fsfreeze`, `ioctl_file_dedupe_range`, `ioctl_getfsuuid`, and compat wrapper `compat_ptr_ioctl`.
- Dependencies: VFS clone/dedupe/fallocate helpers, `bmap`, fiemap infrastructure (`fiemap_fill_next_extent`, `fiemap_prep`), security hooks (`security_file_ioctl*`), freeze/thaw APIs, usercopy helpers, and filesystem-specific flag/xattr ioctls.
- Integration role: provides the generic filesystem ioctl layer used by `sys_ioctl` and `compat_sys_ioctl`, normalizing shared ioctl semantics before handing off to per-filesystem handlers.
- Risks: compat behavior depends on argument layout compatibility; `FIBMAP` is privileged and can still overflow `int`, handled with `-ERANGE`; `do_vfs_ioctl` returns `-ENOIOCTLCMD` internally and that is normalized later to `-ENOTTY`, so callers must preserve that convention.
- Study notes: follow the split between common ioctls handled here and per-filesystem `->unlocked_ioctl`; `fiemap_fill_next_extent` and `fiemap_prep` are reusable helper APIs exported to filesystems.
