# Research: sources/bpf-next/tools/testing/memblock/linux/memory_hotplug.h

Source group: `group-004571-3ab8bf3ed623`
Grouped report: `Docs/researches/groups/group-004571-3ab8bf3ed623_research.md`

## `sources/bpf-next/tools/testing/memblock/linux/memory_hotplug.h`
Purpose: stubbed memory-hotplug header with minimal NUMA/movable-node support. Important symbols are external `movable_node_enabled` and inline `movable_node_is_enabled()`.

Dependencies are `linux/numa.h`, `pfn.h`, `cache.h`, and `types.h`. Integration role is to satisfy memblock interfaces that gate behavior on movable nodes. Risk/study note: actual storage for `movable_node_enabled` must exist elsewhere or linking will fail.
