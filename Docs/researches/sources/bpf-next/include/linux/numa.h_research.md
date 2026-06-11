# Research: sources/bpf-next/include/linux/numa.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/numa.h`
- Purpose: common NUMA helper declarations plus non-NUMA stubs.
- Important symbols/config: `NUMA_NO_MEMBLK`, `numa_valid_node()`, `__initdata_or_meminfo`, `NODE_DATA(nid)`, node-data allocators, nearest-node helpers, `memory_add_physaddr_to_nid()`, `phys_to_target_node()`, `numa_fill_memblks()`, and `numa_map_to_online_node()`.
- Dependencies/integration: under `CONFIG_NUMA` it depends on arch sparsemem and exports hooks used by memory hotplug/topology code; without NUMA it degrades to simple stubs.
- Risks/study notes: behavior changes materially with `CONFIG_NUMA` and `CONFIG_NUMA_KEEP_MEMINFO`; callers must not assume meaningful node mapping when NUMA is disabled because many stubs return `0` or `NUMA_NO_NODE`.
