# Research: sources/bpf-next/include/linux/ns_common.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/ns_common.h`
- Purpose: wraps `ns_common` initialization and reference/active-reference management with inline helpers and invariants for initial namespaces.
- Important symbols/config: `NS_COMMON_INIT`, `ns_common_init()`, `ns_common_init_inum()`, `ns_common_free()`, `ns_ref_*` and `ns_ref_active_*` helpers, `ns_get_unless_inactive()`, plus init-namespace checks `is_ns_init_inum()` and `is_ns_init_id()`.
- Dependencies/integration: relies on `ns_common_types.h`, `refcount`, `vfsdebug`, nsfs uapi constants; ties namespace lifetimes to tree membership and proc/nsfs exposure.
- Risks/study notes: initial namespaces are special-cased to stay at fixed refcounts of 1 with warning checks; misuse of `__ns_ref_*` vs active refs will cause visibility/lifetime mismatches. `ns_get_unless_inactive()` is the safe gate for reopening only active namespaces.
