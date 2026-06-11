# Research: sources/bpf-next/fs/btrfs/ioctl.c

Source group: `group-003538-90eb625deebd`
Grouped report: `Docs/researches/groups/group-003538-90eb625deebd_research.md`

## `sources/bpf-next/fs/btrfs/ioctl.c`
- Purpose: main Btrfs ioctl implementation and dispatcher. It translates userspace ABI structs into internal operations for inode flags, subvolumes/snapshots, device management, scrub/balance/quota, tree search, encoded I/O, send, fs label/features, and shutdown.
- Important symbols/configuration: `btrfs_ioctl()`, `btrfs_compat_ioctl()`, many `BTRFS_IOC_*` handlers, 32-bit compat structs under `CONFIG_64BIT`/`CONFIG_COMPAT`, and io_uring entrypoint `btrfs_uring_cmd()`. `btrfs_fileattr_get/set()` bridge VFS fileattr APIs to Btrfs inode flags.
- Dependencies: heavily coupled to nearly every Btrfs subsystem visible in includes: transactions, roots, qgroups, scrub, send, compression, block groups, uuid tree, defrag, file I/O, fsverity, and locking. It also depends on VFS permission/write-intent helpers (`mnt_want_write_file`, `inode_owner_or_capable`, `capable`).
- Integration role: this is the userspace control plane for Btrfs. Many handlers reserve transactions/metadata, acquire `subvol_sem` or exclusive-op state, mutate persistent root/inode metadata, and coordinate with async kernel paths like ordered extents, relocation, scrub, and io_uring task work.
- Risks: ABI handling is dense and error-prone, especially compat packing and partial-copy semantics. Many operations have subtle concurrency/state gates (`subvol_sem`, `snapshot_lock`, exclusive ops, running send, zoned/extent-tree-v2 feature exclusions). Encoded read/write paths intentionally return with locks held in async cases and rely on follow-up cleanup; that path is correctness-sensitive.
- Study notes: break this file into clusters rather than reading linearly: flag/fileattr handling, subvolume lifecycle, device lifecycle, search/lookup ioctls, maintenance ops, feature/label ops, encoded ioctl/io_uring I/O, then the final dispatcher table.
