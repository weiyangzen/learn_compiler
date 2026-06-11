# Research: sources/bpf-next/fs/netfs/main.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/main.c`
Purpose: top-level netfs support module init/exit, slab/mempool setup, procfs request listing, stats exposure, and delegation to `fscache_init()`. Important symbols/configuration: `netfs_debug` module parameter, request/subrequest slabs and mempools, `/proc/fs/netfs/requests`, and `fs_initcall(netfs_init)`. Dependencies/integration: this is the subsystem root that initializes netfs first-party resources before bringing up FS-Cache. Risks/study notes: init/cleanup ordering matters because request objects may use procfs, stats, and FS-Cache hooks.
