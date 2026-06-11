# Research: sources/bpf-next/fs/mount.h

Source group: `group-003605-2190d3fc789b`
Grouped report: `Docs/researches/groups/group-003605-2190d3fc789b_research.md`

## `sources/bpf-next/fs/mount.h`
- Purpose: internal VFS mount/mount-namespace structure definitions and inline helpers used by path lookup, propagation, and namespace management.
- Important symbols:
  - `struct mnt_namespace`, `struct mount`, `struct mountpoint`, `struct proc_mounts`.
  - Propagation/internal flags `T_SHARED`, `T_UNBINDABLE`, `T_MARKED`, `T_UMOUNT_CANDIDATE`.
  - Helpers such as `real_mount()`, `mnt_has_parent()`, `is_mounted()`, `detach_mounts()`, `is_local_mountpoint()`, `anon_ns_root()`, `move_from_ns()`, `topmost_overmount()`.
  - `mount_lock` plus `mount_writer` / `mount_locked_reader` lock-guard helpers.
- Dependencies/integration:
  - Included by `fs/namei.c` for mount traversal and namespace-aware path walking.
  - References namespace sequencing, rbtrees, fsnotify hooks, and per-cpu mount reference counters.
- Risks/implementation details:
  - `mnt_pprev_for_sb` steals the low bit for `WRITE_HOLD`, so helper accessors must mask/unmask carefully.
  - Tree bookkeeping (`mnt_last_node`, `mnt_first_node`) is updated manually in `move_from_ns()`.
  - Several invariants are comment-documented rather than type-enforced, especially around namespace locking.
- Study notes:
  - `MNT_NS_INTERNAL` is an `ERR_PTR(-EINVAL)` sentinel distinguishing internal mounts from detached/normal ones.
  - `overmount` support indicates stacked mounts beyond the normal parent/child tree.
