# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_adapter.c

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_adapter.c`
- Purpose: manages shared `ice_adapter` objects across PFs of the same physical adapter.
- Important symbols/configuration: global `ice_adapters` xarray indexed by `ice_adapter_xa_index()`; `ICE_ADAPTER_FIXED_INDEX` and `ICE_ADAPTER_INDEX_E825C` force all E825C NACs to share one adapter record; `ice_adapter_get()` reserves or reuses an adapter under `ice_adapters_mutex`; `ice_adapter_put()` decrements refcount and removes/frees on last user.
- Dependencies: uses PCI DSN/device IDs, xarray APIs, refcounting, mutex/spinlock primitives, and `struct ice_adapter` from `ice_adapter.h`.
- Integration role: centralizes shared cross-PF resources like common locks and control-PF linkage, especially important for multi-NAC E825C hardware where DSN is not a safe grouping key.
- Risks: 32-bit systems intentionally hash the 64-bit adapter index into `unsigned long`, so collision detection relies on the cached `adapter->index` plus warnings rather than strict uniqueness; sharing all E825C PFs by fixed index assumes system-wide uniqueness of the embedded device grouping.
- Study notes: the `scoped_guard(mutex, &ice_adapters_mutex)` usage is modern kernel cleanup syntax; the allocation path reserves the xarray slot before allocating to avoid races.
