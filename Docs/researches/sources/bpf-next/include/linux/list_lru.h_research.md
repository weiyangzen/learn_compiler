# Research: sources/bpf-next/include/linux/list_lru.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/list_lru.h`
- Purpose: generic kernel LRU infrastructure with per-node and optional per-memcg subdivision, used by shrinkers and reclaim paths.
- Important symbols: `enum lru_status` for walk callback outcomes; `struct list_lru_one`, `list_lru_node`, `list_lru`, and memcg wrapper types; APIs for init/destroy, add/del, count, isolate, and walk.
- Dependencies/integration: layered on `list.h`, NUMA node iteration, `shrinker`, `xarray`, and memcg support behind `CONFIG_MEMCG`; callbacks operate under internal spinlocks and integrate directly with reclaim scanners.
- Risks/study notes: add/del semantics only ignore duplicates within the same resolved sublist, so callers must pass consistent `nid`/`memcg`; callbacks may drop/reacquire the lock but must return with it held according to the API contract.
