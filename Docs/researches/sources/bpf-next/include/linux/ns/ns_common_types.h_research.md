# Research: sources/bpf-next/include/linux/ns/ns_common_types.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/ns/ns_common_types.h`
- Purpose: defines the common namespace base type and type-generic helpers shared across cgroup/ipc/mount/net/pid/time/user/uts namespaces.
- Important symbols/config: `struct ns_common` embeds `refcount_t __ns_ref`, `u32 ns_type`, cached `dentry`, `proc_ns_operations`, `inum`, plus either `struct ns_tree` or `struct rcu_head`; `_Generic` helpers map namespace pointers to `ns_common`, init inode/id, init object, ops, and type flags; `FOR_EACH_NS_TYPE` derives `CLONE_NS_ALL` and `ns_common_type()`.
- Dependencies/integration: pulls in `nstree_types.h`, `rbtree`, `refcount`, `uapi/linux/sched.h`; integrates namespace objects with proc/nsfs operations and tree indexing.
- Risks/study notes: the two-tier lifetime model is the main design point here; `__ns_ref` controls memory lifetime while `__ns_ref_active` in `struct ns_tree` controls visibility/resurrection. `_Generic` usage makes type coverage explicit but easy to break if a new namespace type is added incompletely.
