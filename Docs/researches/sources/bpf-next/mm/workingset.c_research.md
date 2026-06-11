# Research: sources/bpf-next/mm/workingset.c

Source group: `group-004023-c8b4e7d6235a`
Grouped report: `Docs/researches/groups/group-004023-c8b4e7d6235a_research.md`

## `sources/bpf-next/mm/workingset.c`
- Purpose: tracks refault distance and workingset transitions using shadow entries stored in xarrays after eviction; key pieces are `pack_shadow()/unpack_shadow()`, `workingset_eviction()`, `workingset_test_recent()`, `workingset_refault()`, and the `shadow_nodes` shrinker.
- Integration: ties memcg+lruvec state to page-cache/swap reclaim; updates VM stats such as `WORKINGSET_REFAULT_*`, `WORKINGSET_ACTIVATE_*`, `WORKINGSET_RESTORE_*`; when `CONFIG_LRU_GEN` is enabled, the logic switches to generation/tier-aware tokens (`lru_gen_eviction/refault`).
- Risks/study notes: refault distance arithmetic intentionally tolerates counter wrap and can misclassify very old shadows; memcg IDs may be recycled, causing speculative false activations; shadow-node reclaim relies on xarray and inode lock ordering and only expects nodes containing value entries.
