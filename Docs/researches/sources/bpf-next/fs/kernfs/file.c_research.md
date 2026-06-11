# Research: sources/bpf-next/fs/kernfs/file.c

Source group: `group-003603-dc4c0c156c83`
Grouped report: `Docs/researches/groups/group-003603-dc4c0c156c83_research.md`

## `sources/bpf-next/fs/kernfs/file.c`
- Purpose: core file-operation layer for `kernfs` regular files, covering open/read/write/llseek/poll/mmap/notify and the lifecycle of per-open state.
- Important symbols: `struct kernfs_open_node` tracks shared state per `kernfs_node` (`event`, `poll`, `files`, `nr_mmapped`, `nr_to_release`); `kernfs_seq_*` adapts `seq_file` to active-reference rules; `kernfs_file_read_iter` and `kernfs_fop_write_iter` dispatch to `kernfs_ops`; `kernfs_notify()` bumps poll state and schedules fsnotify delivery; `kernfs_file_fops` is the VFS entrypoint; `__kernfs_create_file()` allocates and registers a file node while caching op-presence in flags.
- Dependencies/configuration: relies heavily on `kernfs-internal.h` types, `kernfs_get_active()/kernfs_put_active()`, `kernfs_locks->open_file_mutex[]`, RCU, `seq_file`, `fsnotify`, `vm_operations_struct`, and `struct kernfs_ops` callbacks from higher layers such as sysfs/cgroup-style users.
- Integration role: this is the bridge between generic VFS calls and subsystem-defined `kernfs_ops`, with extra machinery to serialize callbacks per open file, keep nodes alive during operations, and coordinate drain/release for deactivation/removal.
- Risks: callback correctness is lock-order sensitive (`of->mutex`, active refs, mmap paths); partial writes are intentionally unsupported; `seq_file` error handling around `ERR_PTR(-ENODEV)` is subtle; mmap/release accounting must stay consistent with `nr_mmapped`/`nr_to_release`; notification queueing uses a custom singly linked pending list under spinlock and RCU.
- Study notes: trace the open path (`kernfs_fop_open` -> `kernfs_get_open_node` -> optional `ops->open`) and close/drain paths together; understand why op-presence is cached in `kn->flags` for checks outside active refs; compare poll semantics with the comment block near `kernfs_generic_poll()`.
