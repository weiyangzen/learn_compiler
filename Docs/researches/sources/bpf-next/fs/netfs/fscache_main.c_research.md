# Research: sources/bpf-next/fs/netfs/fscache_main.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/fscache_main.c`
Purpose: FS-Cache subsystem init/exit plus hash primitive definition. Important symbols: exported `fscache_wq`, `fscache_hash()`, `fscache_init()`, `fscache_exit()`, cookie slab creation, and tracepoint exports. Dependencies/integration: startup order is workqueue -> proc -> cookie slab, teardown reverses that and also shuts down the global cookie LRU timer. Risks/study notes: the hash is explicitly arch-stable because hash bits may reach disk, so changes here are ABI/on-disk sensitive.
