# Research: sources/bpf-next/fs/orangefs/dcache.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/dcache.c`
- Purpose: dentry revalidation for OrangeFS, keeping cached positive and negative dentries coherent with the userspace-backed server state.
- Important symbols: `orangefs_revalidate_lookup()`, `orangefs_d_revalidate()`, `orangefs_dentry_operations`.
- Dependencies: OrangeFS op allocation/service path (`op_alloc`, `service_operation`, `match_handle`, `orangefs_inode_check_changed`) and VFS dentry timeout state via `dentry->d_fsdata`.
- Integration role: provides timeout-based validation for path lookup results, with cheap fast-path until timeout expiry and server lookup/getattr checks afterward.
- Risks: negative dentry logic is subtle; only `-ENOENT` preserves a negative dentry. `LOOKUP_RCU` is explicitly unsupported (`-ECHILD`). Root handle dentries skip lookup validation entirely.
- Study notes: revalidation is two-stage for positive dentries: confirm name still resolves to same handle, then call `orangefs_inode_check_changed()` to validate inode attributes.
