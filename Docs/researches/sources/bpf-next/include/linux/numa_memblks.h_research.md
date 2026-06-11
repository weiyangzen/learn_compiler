# Research: sources/bpf-next/include/linux/numa_memblks.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/numa_memblks.h`
- Purpose: defines early-boot NUMA memory-block inventory and distance-table APIs when `CONFIG_NUMA_MEMBLKS` is enabled.
- Important symbols/config: `struct numa_memblk`, `struct numa_meminfo`, `NR_NODE_MEMBLKS`, add/remove/cleanup/init functions, global `numa_distance_cnt`, and NUMA emulation interfaces under `CONFIG_NUMA_EMU`; `CONFIG_NUMA_KEEP_MEMINFO` re-exports mapping hooks.
- Dependencies/integration: used during early topology discovery/boot memory setup before full runtime NUMA structures exist.
- Risks/study notes: the fixed block count (`MAX_NUMNODES * 2`) is an obvious limit; much of this is `__init`, so it is boot-path only unless keep-meminfo is enabled.
