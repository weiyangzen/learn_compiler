# Research: sources/bpf-next/fs/cachefiles/main.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/main.c`
- **Purpose:** Module initialization/exit and miscdevice registration for CacheFiles.
- **Important symbols:** module param `cachefiles_debug`, global slab `cachefiles_object_jar`, `cachefiles_init()`, `cachefiles_exit()`, miscdevice `cachefiles_dev`.
- **Dependencies:** miscdevice core, slab allocator, optional error injection registration.
- **Integration role:** Brings up `/dev/cachefiles`, the object slab, and module-wide debug control; teardown reverses that order.
- **Risks:** Small file, but init ordering matters: error injection registration precedes device registration; slab allocation failure unwinds both.
- **Study notes:** Useful for understanding module entrypoints and where daemon open requests come from.
