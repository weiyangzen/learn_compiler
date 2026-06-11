# Research: sources/bpf-next/drivers/base/node.c

Source group: `group-001055-e201dd0a96c3`
Grouped report: `Docs/researches/groups/group-001055-e201dd0a96c3_research.md`

## `sources/bpf-next/drivers/base/node.c`
- Purpose: implements `/sys/devices/system/node`, including per-node stats, CPU/memory links, heterogeneous memory access relationships, and optional memory-side cache descriptors.
- Important symbols/config: `node_subsys`, `node_devices[]`, `register_node()`, `unregister_node()`, `register_cpu_under_node()`, `register_memory_blocks_under_nodes()`, `node_read_meminfo()/numastat()/vmstat()/distance()`. Feature-heavy around `CONFIG_MEMORY_HOTPLUG`, `CONFIG_HMEM_REPORTING`, `CONFIG_NUMA`, `CONFIG_MEMORY_FAILURE`.
- Dependencies/integration: consumes memory-block devices from `memory.c`, memblock topology for early RAM, VM/node accounting APIs, hugetlb/compaction/reclaim registration hooks, and sysfs groups for CPU and memory-node relationships.
- Risks: sysfs link symmetry must stay balanced. Early-memory node/zone inference is heuristic and explicitly invalidates `mem->zone` for multi-node/multi-zone blocks. HMEM performance attrs are partially dynamic: files are added after access-class device creation and updated with `sysfs_notify()`.
- Study notes: good entry point for NUMA exposure policy. Track the distinction between node devices themselves, per-access child devices (`access%u`), and optional `memory_side_cache/indexN` devices.
