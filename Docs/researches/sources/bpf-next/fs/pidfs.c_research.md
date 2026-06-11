# Research: sources/bpf-next/fs/pidfs.c

Source group: `group-003651-1ae38aea8b5e`
Grouped report: `Docs/researches/groups/group-003651-1ae38aea8b5e_research.md`

## `sources/bpf-next/fs/pidfs.c`
Purpose: implements `pidfs`, a pseudo-filesystem backing pidfds with inode/file semantics, exportable file handles, xattrs, poll/ioctl support, and deferred per-pid attribute lifetime management.

- Important symbols/configuration:
  - Root/global state: `pidfs_root_path`, `pidfs_mnt`, `pidfs_ino_ht`, `pidfs_attr_cachep`.
  - Inode numbering:
    - `pidfs_alloc_ino()` uses a 64-bit cookie on 64-bit systems or split ino/generation on 32-bit.
    - `pidfs_encode_fh()` exports the 64-bit pid inode identity as `FILEID_KERNFS`.
  - Per-pid state:
    - `struct pidfs_attr` contains xattrs and anonymous exit/coredump metadata.
    - `pidfs_register_pid()`, `pidfs_exit()`, `pidfs_coredump()`, `pidfs_free_pid()` manage lifecycle and published attributes.
  - File behavior:
    - `pidfd_poll()` signals task exit.
    - `pidfd_ioctl()` handles namespace-opening ioctls and extensible `PIDFD_GET_INFO`.
    - `pidfs_file_release()` implements `PIDFD_AUTOKILL`.
  - Export/stash path:
    - `pidfs_fh_to_dentry()` resolves file handles back to live pid dentries.
    - `pidfs_stash_dentry()` and `pidfs_stashed_ops` integrate with stashed-dentry infrastructure.
  - Xattr support:
    - trusted xattrs only, via `simple_xattrs`.
    - `pidfs_listxattr()`, `pidfs_xattr_get()`, `pidfs_xattr_set()`.
  - Filesystem registration:
    - `pidfs_init_fs_context()` uses `init_pseudo()`, sets export/dentry/xattr ops.
    - `pidfs_init()` initializes hash table, slab cache, and mounts the pseudo-fs.
- Dependencies:
  - Uses pid/task/ns/cgroup/core-dump internals, rhashtable, llist/workqueue cleanup, pseudo-fs helpers, simple_xattrs, exportfs, and pidfd UAPI constants.
- Integration role:
  - Replaces anonymous pidfd backing with a real pseudo-filesystem object model, enabling stable inode/file-handle identity, richer ioctls, xattrs, and namespace-aware export/open-by-handle behavior.
- Risks:
  - Concurrency around `pid->attr` is central: `pidfs_register_pid()`, `pidfs_exit()`, and readers use barriers/spinlocks to publish partial vs complete exit/coredump info safely.
  - Exported file handles only resolve live, non-exited tasks within the caller’s pid namespace hierarchy.
  - `PIDFD_AUTOKILL` in `release()` is intentionally forceful and currently excludes kthreads/user workers.
- Study notes:
  - Follow three lifetimes separately: `struct pid`, `pidfs_attr`, and stashed dentries/inodes.
  - `PIDFS_PID_DEAD` is the guard that prevents creating pidfs objects once exit bookkeeping can no longer be guaranteed.
  - `pidfd_info()` is the main extensible ABI surface; it carefully handles variable struct sizes and supported-mask reporting.
