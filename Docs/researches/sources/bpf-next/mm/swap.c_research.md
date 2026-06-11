# Research: sources/bpf-next/mm/swap.c

Source group: `group-004019-2a2c71fc8e36`
Grouped report: `Docs/researches/groups/group-004019-2a2c71fc8e36_research.md`

## `sources/bpf-next/mm/swap.c`
- Purpose: implements core folio/LRU batching and release paths, plus global swap VM tunables such as `page_cluster`.
- Important symbols: per-CPU `cpu_fbatches` holds deferred `folio_batch` queues for LRU add, activate, deactivate, lazyfree, and move-tail operations; `folio_batch_add_and_move()` is the common batching entry.
- Folio lifecycle: `__folio_put()` handles final release for normal, zone-device, and hugetlb folios; `folios_put_refs()` / `release_pages()` batch refcount drops, LRU removal, memcg uncharge, and final freeing.
- LRU transitions: `folio_add_lru()`, `folio_mark_accessed()`, `folio_activate()`, `folio_deactivate()`, `deactivate_file_folio()`, `folio_mark_lazyfree()`, and `folio_rotate_reclaimable()` implement the visible folio state machine; behavior changes under `CONFIG_LRU_GEN`.
- Drain/control paths: `lru_add_drain*()` flush per-CPU batches; SMP `lru_add_drain_all()` uses a global generation counter and workqueues to avoid repeated full-system drains; `lru_cache_disable()` synchronizes against readers with RCU before draining all CPUs.
- Risks/study notes: correctness depends on exact lock/preemption/IRQ discipline and on `folio_test_clear_lru()` ownership rules; `page_cluster` is set here but consumed by swap readahead in `swap_state.c`; memcg reparenting only moves list/accounting state, not individual folios.
