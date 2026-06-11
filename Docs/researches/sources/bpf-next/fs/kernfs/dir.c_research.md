# Research: sources/bpf-next/fs/kernfs/dir.c

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/kernfs/dir.c`
Purpose: kernfs directory and namespace/name management layer: node naming/path utilities, rbtree child indexing, active-reference lifecycle, creation/removal/rename, lookup, readdir, and directory syscall glue.

Important symbols/configuration: path/name helpers (`kernfs_name()`, `kernfs_path_from_node*()`, `pr_cont_kernfs_*()`), namespace hashing/comparison (`kernfs_ns_id()`, `kernfs_name_hash()`), sibling tree operations (`kernfs_link_sibling()`, `kernfs_unlink_sibling()`), active protection (`kernfs_get_active()`, `kernfs_put_active()`, `kernfs_drain()`), object lifetime (`kernfs_get()/put()`, IDR-based `kn->id` allocation), creation APIs (`kernfs_create_root()`, `kernfs_new_node()`, `kernfs_add_one()`, `kernfs_create_dir_ns()`), visibility/removal (`kernfs_activate()`, `kernfs_show()`, `kernfs_remove()`, `kernfs_remove_self()`), and VFS glue (`kernfs_dops`, `kernfs_dir_iops`, `kernfs_dir_fops`).

Dependencies/integration: relies on `kernfs_root` semaphores (`kernfs_rwsem`, `kernfs_iattr_rwsem`, `kernfs_supers_rwsem`), RCU for parent/name access, security labeling via `security_kernfs_init_security()`, per-super inode lookup/creation, fsnotify-related inode nlink clearing, and syscall ops callbacks supplied by kernfs users.

Risks: concurrency complexity is the dominant theme. Removal intentionally deactivates, drains, unlinks, and refcounts nodes in several phases, sometimes dropping locks. `kernfs_remove_self()` breaks active protection deliberately and is easy to misuse conceptually. Readdir uses hash values as `ctx->pos`, so iteration stability is tied to name/hash ordering, not inode numbers. The file documents known fsnotify gaps for removals triggered indirectly by writes.

Study notes: the two core models are “name lookup via namespace-aware sibling rbtree” and “lifetime via base refcount plus active refcount with deactivation bias”. If those make sense, the rest of the file is much easier to follow.
