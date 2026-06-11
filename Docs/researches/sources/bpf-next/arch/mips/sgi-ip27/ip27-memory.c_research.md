# Research: sources/bpf-next/arch/mips/sgi-ip27/ip27-memory.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip27/ip27-memory.c`
- Purpose: NUMA memory discovery, node-distance computation, node-data placement, and memblock population for IP27.
- Key symbols: `__node_data[]`, `__node_distances[][]`, `compute_node_distance()`, `init_topology_matrix()`, `slot_psize_compute()`, `mlreset()`, `szmem()`, `node_mem_init()`, `prom_meminit()`, `arch_zone_limits_init()`.
- Dependencies/integration: consumes KL config board/router/memory-bank data, calls CPU/node probing and replication setup, programs Hub region/CALIAS settings, and publishes per-node `pglist_data`.
- Risks/study notes: several comments call out hacks and assumptions, especially around slot sizing and replicated text. `node_mem_init()` places node metadata directly at the first free PFN on that node rather than through a higher-level allocator.
