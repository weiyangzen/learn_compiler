# Research: sources/bpf-next/mm/numa.c

Source group: `group-004012-ef20525cfc25`
Grouped report: `Docs/researches/groups/group-004012-ef20525cfc25_research.md`

## `sources/bpf-next/mm/numa.c`
Purpose: minimal NUMA node-data allocation support plus fallback stubs for memory-hotplug node resolution.

Important symbols/configuration:
- Exported global `node_data[MAX_NUMNODES]`.
- `alloc_node_data()` allocates and zeroes `pg_data_t` from memblock, preferring node-local memory via `memblock_phys_alloc_try_nid()`.
- `alloc_offline_node_data()` allocates `pg_data_t` for offline nodes.
- Stub exports, compiled only if arch code does not provide them: `memory_add_physaddr_to_nid()` and `phys_to_target_node()`.

Dependencies/integration role:
- Early boot code depends on memblock, `early_pfn_to_nid()`, and `__va()` to establish per-node `pglist_data`.
- Hotplug / generic NUMA paths can fall back to the exported stub resolvers, defaulting to node 0.

Risks:
- Stubbed node-resolution helpers silently collapse unknown topology to node 0 after a one-time log, which is safe but topology-inaccurate.
- `alloc_offline_node_data()` assigns `node_data[nid]` but leaves the local `pgdat` variable unused; the function is intentionally minimal.

Study notes:
- This file is small but foundational: it is the bridge from parsed topology to concrete `NODE_DATA(nid)` structures.
