# Research: sources/bpf-next/mm/swap.h

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/swap.h`
- Purpose: internal swap MM header defining cluster geometry, swap-cluster metadata, inline lookup/locking helpers, and prototypes for swap cache and swap I/O paths.
- Important symbols/config: `SWAPFILE_CLUSTER` is `HPAGE_PMD_NR` with `CONFIG_THP_SWAP`, otherwise `256`; `swap_entry_order(order)` collapses to `0` without THP swap; `struct swap_cluster_info` carries cluster lock, usage count, flags, swap table pointer, optional overflow table, and list links.
- Lookup helpers: `__swap_type_to_info()`, `__swap_entry_to_info()`, `__swap_offset_to_cluster()`, and `swp_cluster_offset()` map types/entries/offsets to the owning `swap_info_struct` and cluster; helpers warn if device refs appear dead.
- Locking contract: `swap_cluster_lock()` / `swap_cluster_get_and_lock()` protect cluster metadata and swap-table entries; comments explicitly require callers to stabilize the swap device via refcount or higher-level locks.
- Swap-cache contract: declarations for `folio_alloc_swap()`, `folio_dup_swap()`, `folio_put_swap()`, `swap_cache_*()`, `read_swap_cache_async()`, `swapin_readahead()`, and `swapin_folio()` define the main cross-file interfaces used by `swap_state.c` and `swapfile.c`.
- Risks/study notes: many helpers are only safe when the entry/type is already known-valid; `folio_matches_swap_entry()` is critical for large-folio alignment races; the `#else !CONFIG_SWAP` stubs silently degrade behavior, so call sites must tolerate NULL / `-EINVAL` returns.
