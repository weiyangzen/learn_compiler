# Research: sources/bpf-next/drivers/base/map.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/map.c`
- Purpose: `kobj_map` implementation for mapping `dev_t` ranges to probe callbacks that return `kobject`s.
- Important symbols: `struct kobj_map`, `kobj_map()`, `kobj_unmap()`, `kobj_lookup()`, `kobj_map_init()`.
- Data structure: 255 hash buckets indexed by major number, each containing `struct probe` chains ordered by `range`; a wide “base” probe can act as fallback.
- Dependencies: module refcounting, `dev_t` major arithmetic, mutex protection, and caller-supplied probe/lock callbacks.
- Integration role: classic block/char device number to object lookup helper used by higher-level subsystems to resolve opens/lookups against registered device ranges.
- Risks / study notes: comment explicitly says the data structure is not ideal for large `dev_t` spaces; `kobj_lookup()` retries if a candidate probe returns `NULL`; only the probe callback itself is protected by the module refcount according to the in-code comment.
