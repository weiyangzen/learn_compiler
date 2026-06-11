# Research: sources/bpf-next/include/xen/grant_table.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/grant_table.h`
Core Xen grant-table API for sharing/mapping foreign memory: grant ref allocation/free, foreign access lifecycle, map/unmap op builders, suspend/resume, page cache support, DMA grant allocation, async unmap queues, batch retry helpers, and grant-iteration utilities. It is a central Xen memory-sharing boundary with many dependencies; risks are very high around ref/handle lifetime, async completion ordering, PV vs HVM address treatment in `gnttab_set_map_op`, and page-private/foreign metadata correctness.
