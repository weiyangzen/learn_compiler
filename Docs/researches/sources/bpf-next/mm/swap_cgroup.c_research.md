# Research: sources/bpf-next/mm/swap_cgroup.c

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/swap_cgroup.c`
- Purpose: stores per-swap-entry memcg IDs in a compact side map, allowing swap charge ownership to survive after folios leave memory.
- Data layout: `struct swap_cgroup` is one `atomic_t` packing `ID_PER_SC` `unsigned short` IDs; `ID_SHIFT`/`ID_MASK` derive bit positions, and compile-time assertions enforce the packing assumptions.
- Important symbols: `__swap_cgroup_id_lookup()` reads one packed ID; `__swap_cgroup_id_xchg()` atomically swaps one ID field; public `swap_cgroup_record()`, `swap_cgroup_clear()`, and `lookup_swap_cgroup_id()` operate on contiguous swap entries.
- Lifecycle: `swap_cgroup_swapon()` allocates a zeroed packed map with `vzalloc()` and publishes it under `swap_cgroup_mutex`; `swap_cgroup_swapoff()` detaches and frees it.
- Integration role: used by swap activation/deactivation (`swapfile.c`) and by swap charge/uncharge paths to persist memcg identity independently of the folio or swap cache.
- Risks/study notes: `swap_cgroup_clear()` assumes all entries in the cleared range share the same prior ID and asserts if they do not; per-entry updates are lockless/atomic once the map exists, so safety relies on higher-level swap-slot ownership rules.
