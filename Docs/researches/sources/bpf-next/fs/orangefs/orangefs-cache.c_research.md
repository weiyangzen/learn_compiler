# Research: sources/bpf-next/fs/orangefs/orangefs-cache.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-cache.c`
- Purpose: caches and allocators for OrangeFS kernel operations plus tag generation and debug naming.
- Important symbols: `op_cache_initialize()`, `op_cache_finalize()`, `op_alloc()`, `op_release()`, `orangefs_new_tag()`, `get_opname_string()`.
- Dependencies: slab allocator with usercopy whitelist, global current credentials, op type constants from protocol headers.
- Integration role: every OrangeFS RPC starts from `op_alloc()`, which zero-initializes, assigns a unique tag, default credentials, list state, and completion object.
- Risks: `get_opname_string()` is manual and must be kept in sync with protocol op codes; tag counter wraps from `0` back to `100`.
- Study notes: `kmem_cache_create_usercopy()` deliberately allows copying the tag-through-upcall region, matching `/dev/pvfs2-req` transport behavior.
