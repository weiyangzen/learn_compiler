# Research: sources/bpf-next/mm/readahead.c

Source group: `group-004015-8134a4f3a0f8`
Grouped report: `Docs/researches/groups/group-004015-8134a4f3a0f8_research.md`

## `sources/bpf-next/mm/readahead.c`
- Purpose: address_space-level file readahead policy and execution, including synchronous, asynchronous, forced, and expandable readahead windows.
- Important symbols/config: `file_ra_state_init()`, `page_cache_ra_unbounded()`, `do_page_cache_ra()`, `force_page_cache_ra()`, `page_cache_sync_ra()`, `page_cache_async_ra()`, `page_cache_ra_order()`, `readahead_expand()`, plus sizing heuristics `get_init_ra_size()` / `get_next_ra_size()`.
- Dependencies: page cache/xarray operations, folio allocation and insertion, filesystem `a_ops->readahead` / `->read_folio`, blk plugging, PSI memstall accounting, backing-device IO size hints, `fadvise` syscall path.
- Integration role: central policy engine between page-cache misses / `PG_readahead` triggers and filesystem read submission. It also manages large-folio-aware readahead via `ra->order`.
- Risks/study notes: comments explicitly note inconsistencies in async-tail calculation when the actual start differs from the accessed page. Large-folio readahead can fall back to base-page logic on allocation/cache conflicts. This file is policy-heavy: studying state transitions in `struct file_ra_state` is more important than memorizing individual helpers.
