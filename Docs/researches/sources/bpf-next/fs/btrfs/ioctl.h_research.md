# Research: sources/bpf-next/fs/btrfs/ioctl.h

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/ioctl.h`
- Purpose: public internal header for ioctl-related entrypoints shared across Btrfs sources.
- Important symbols: declarations for `btrfs_ioctl`, `btrfs_compat_ioctl`, `btrfs_fileattr_get/set`, `btrfs_ioctl_get_supported_features`, `btrfs_sync_inode_flags_to_i_flags`, `btrfs_update_ioctl_balance_args`, `btrfs_uring_cmd`, and `btrfs_uring_read_extent_endio`.
- Dependencies: forward-declares `struct file`, `dentry`, `mnt_idmap`, `file_kattr`, `io_uring_cmd`, `btrfs_inode`, `btrfs_fs_info`, and `btrfs_ioctl_balance_args`.
- Integration role: exposes the ioctl dispatch surface plus a few helpers needed outside `ioctl.c`, notably fileattr sync, balance status export, and io_uring encoded-I/O completion plumbing.
- Risks: small header, but it defines the callable boundary for code that assumes ioctl-side locking and ABI semantics; mismatched declarations would be high impact.
- Study notes: useful as the compact index of which `ioctl.c` helpers are intended to be reused elsewhere versus kept file-local.
