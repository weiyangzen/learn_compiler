# Research: sources/bpf-next/drivers/of/of_numa.c

Source group: `group-002940-2955b3dbef62`
Grouped report: `Docs/researches/groups/group-002940-2955b3dbef62_research.md`

## `sources/bpf-next/drivers/of/of_numa.c`
- Purpose: parses NUMA topology from DT CPU, memory, and distance-map nodes.
- Important symbols/config: `of_numa_parse_cpu_nodes()`, `of_numa_parse_memory_nodes()`, `of_numa_parse_distance_map_v1()`, `of_node_to_nid()`, `of_numa_init()`.
- Dependencies/integration: uses OF address/resource helpers, `numa_add_memblk()`, `numa_set_distance()`, `numa_nodes_parsed`, and arch NUMA definitions from `asm/numa.h`.
- Risks/study notes: `numa-node-id` errors are tolerated only when the property is absent; invalid IDs or malformed distance values abort parsing; `of_node_to_nid()` walks parents, so placement can inherit from ancestors.
