# Research: sources/bpf-next/kernel/user_namespace.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/user_namespace.c`
- Purpose: user-namespace lifecycle, UID/GID/projid mapping logic, `/proc/*/{uid,gid,projid}_map` write/read handlers, setgroups policy, and namespace install/get-owner plumbing.
- Important symbols: `create_user_ns()`, `free_user_ns()`, `map_id_{down,up}` families, `map_write()`, `proc_*_map_write()`, `proc_setgroups_write()`, `userns_operations`.
- Dependencies/config: depends heavily on `ucounts`, security hooks, namespace trees, proc/seq infrastructure, idmap extent arrays, sorting/bsearch, and capability checks including `CAP_SETFCAP`.
- Integration role: this is the kernel’s authoritative implementation of nested user namespace creation and id translation, bridging credentials, procfs control files, and namespace switching.
- Risks: idmap permission rules are security-critical and intentionally subtle, especially `verify_root_map()` and `new_idmap_permitted()`; map publication uses memory barriers and must remain write-once; freeing walks parent chains asynchronously through work and RCU.
- Study notes: there are two major halves: namespace creation/destruction (`create_user_ns`, `free_user_ns`) and idmap maintenance (`map_write`, lookup helpers). The static/base-extents vs heap/sorted-extents split is important for performance and ABI scale.
