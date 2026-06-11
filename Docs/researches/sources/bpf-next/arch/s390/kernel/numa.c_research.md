# Research: sources/bpf-next/arch/s390/kernel/numa.c

Source group: `group-000868-343971c70d63`
Grouped report: `Docs/researches/groups/group-000868-343971c70d63_research.md`

## `sources/bpf-next/arch/s390/kernel/numa.c`
Purpose: minimal NUMA bootstrap for s390, effectively initializing a single-node topology.

Important symbols/configuration: `numa_setup()` clears `node_possible_map`, enables node 0, allocates `pg_data_t` for all possible nodes, and sets node 0 span/pages/id.

Dependencies: memblock allocator, node/zone core.

Integration role: supplies early NUMA state before generic memory management comes up.

Risks: despite allocating `NODE_DATA(nid)` for all `MAX_NUMNODES`, only node 0 is marked possible/online here; this file does not expose any dynamic NUMA discovery.

Study notes: visible code suggests a stub/single-node implementation rather than rich NUMA topology parsing.
