# Research: sources/bpf-next/mm/swap_state.c

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/swap_state.c`
- Purpose: implements swap cache lookup/mutation and swapin readahead policy, centered around `swap_space` as the pseudo-address_space for swapped folios.
- Important symbols: `swap_cache_get_folio()/has_folio()/get_shadow()` read cluster-local swap-table entries; `__swap_cache_add_folio()`, `__swap_cache_del_folio()`, and `__swap_cache_replace_folio()` are the low-level mutation primitives under cluster lock.
- Swapin path: `__swap_cache_prepare_and_add()` locks/charges a new folio, binds it to an entry, and adds it to the LRU; `swap_cache_alloc_folio()`, `swapin_folio()`, and `read_swap_cache_async()` are the main allocation/read entrypoints used during faults and readahead.
- Readahead policy: cluster-based readahead uses `page_cluster`; VMA-based readahead stores `(addr, window, hits)` in `vma->swap_readahead_info`; `swap_update_readahead()` increments hit stats when `PG_readahead` folios are consumed.
- Config/exports: `enable_vma_readahead` is a sysfs knob under `/sys/kernel/mm/swap/vma_ra_enabled`; `show_swap_cache_info()` exposes cache/free totals; `swap_space` disables writeback tags in init.
- Risks/study notes: large-folio swapin races intentionally fall back to order-0 by returning `NULL` on `-EEXIST`; correctness depends on swap-table count semantics from `swap_table.h`; VMA readahead walks PTEs opportunistically and skips entries if device refs cannot be acquired.
