# Research: sources/bpf-next/kernel/nscommon.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/nscommon.c`
- Purpose: shared initialization, teardown, ownership, and active-reference mechanics for `struct ns_common` namespace objects.
- Important symbols: `__ns_common_init()`, `__ns_common_free()`, `ns_owner()`, `__ns_ref_active_put()`, `__ns_ref_active_get()`, `may_see_all_namespaces()`.
- Configuration: `CONFIG_DEBUG_VFS` enables `ns_debug()` to assert that `ns_type` matches the supplied `proc_ns_operations`.
- Dependencies: proc namespace inode allocation (`proc_alloc_inum()`/`proc_free_inum()`), namespace tree helpers, user namespace ownership callbacks, and atomic/refcount helpers.
- Integration role: every namespace type that embeds `ns_common` can reuse this bootstrap and participate in the owner/active namespace tree model.
- Risks and study notes: active references cascade through owning user namespaces; the comments document resurrection and teardown invariants, so bugs here would affect liveness and visibility across namespace hierarchies. Initial namespaces are special-cased as always active.
