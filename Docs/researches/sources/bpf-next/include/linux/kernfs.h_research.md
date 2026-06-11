# Research: sources/bpf-next/include/linux/kernfs.h

Source group: `group-003768-b425379879ac`
Grouped report: `Docs/researches/groups/group-003768-b425379879ac_research.md`

## `sources/bpf-next/include/linux/kernfs.h`
- Purpose: full public interface for kernfs, the pseudo-filesystem layer underlying sysfs-like trees, with its node model, file ops, namespace handling, and root/superblock plumbing.
- Important symbols/config:
  - node model: `struct kernfs_node`, `enum kernfs_node_type`, `enum kernfs_node_flag`, `kernfs_type()`, ID helpers.
  - root/file abstractions: `struct kernfs_root`, `struct kernfs_open_file`, `struct kernfs_ops`, `struct kernfs_syscall_ops`, `struct kernfs_fs_context`.
  - creation/manipulation APIs: `kernfs_create_root()`, `kernfs_create_dir*_ns()`, `__kernfs_create_file()`, `kernfs_create_link()`, `kernfs_activate()`, `kernfs_remove()`, `kernfs_rename_ns()`, `kernfs_notify()`.
  - config/flags: `KERNFS_ROOT_*`, `KERNFS_NS`, hashed lock sizing via `NR_KERNFS_LOCK_BITS`.
- Dependencies: VFS types, IDR/RB tree/list/mutex/rwsem/waitqueue/RCU infrastructure, uid/gid types, poll/mmap/seq_file support.
- Integration role: generic object tree and file-serving layer used by sysfs/cgroup-like subsystems that want filesystem exposure without full VFS locking semantics.
- Risks:
  - reference vs active-reference rules are explicit and easy to misuse;
  - namespace-enabled directories require non-NULL child namespace tags;
  - many operations degrade to `-ENOSYS` stubs when `CONFIG_KERNFS` is off.
- Study notes: the header documents scalability work via hashed global locks, indicating open-file tracking contention was an explicit design concern.
