# Research: sources/bpf-next/include/linux/memcontrol.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memcontrol.h`
Massive header for cgroup memory accounting, reclaim, LRU integration, object cgroups, socket accounting, writeback, zswap, kmem, and v1/v2 compatibility. Core visible structures are `mem_cgroup`, `mem_cgroup_per_node`, `obj_cgroup`, threshold types, reclaim iterators, plus many inline helpers for folio-to-memcg/objcg lookup, charging/uncharging, lruvec selection, event counting, protection calculations, writeback tracking, socket pressure, and shrinker integration.
Dependencies are correspondingly broad: cgroups, VM stats, writeback, shrinkers, folios, RCU, static keys, and multiple configs (`CONFIG_MEMCG`, `CONFIG_MEMCG_V1`, `CONFIG_CGROUP_WRITEBACK`, `CONFIG_ZSWAP`, `CONFIG_MEM_ALLOC_PROFILING`, etc.). Integration role is central to MM and BPF-visible accounting behavior; main risks are configuration-dependent semantics, lifetime rules around folio/object/memcg binding, and the large number of inline fast paths that assume precise locking or RCU context.
