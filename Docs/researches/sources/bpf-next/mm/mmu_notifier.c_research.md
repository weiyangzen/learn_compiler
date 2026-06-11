# Research: sources/bpf-next/mm/mmu_notifier.c

Source group: `group-004011-d38a90c8496a`
Grouped report: `Docs/researches/groups/group-004011-d38a90c8496a_research.md`

## `sources/bpf-next/mm/mmu_notifier.c`
- Purpose: global MMU notifier and interval-notifier implementation for external subsystems that mirror or react to MM mappings.
- Important symbols/config: `mmu_notifier_subscriptions`; invalidate flow `__mmu_notifier_invalidate_range_start()/end()`; registration APIs `mmu_notifier_register()`, `mmu_notifier_get_locked()`, `mmu_notifier_put()`, `mmu_notifier_unregister()`; interval APIs `mmu_interval_notifier_insert*()`, `mmu_interval_read_begin()`, `mmu_interval_notifier_remove()`.
- Key dependencies: global `srcu`; per-mm subscription storage on `mm->notifier_subscriptions`; interval tree for range subscriptions; `mm_take_all_locks()` serialization; waitqueue/deferred list for interval-tree updates during invalidation.
- Integration role: provides two parallel notification models: hlist-based full-mm/range callbacks and interval-tree-based collision/retry tracking. `exit_mmap()` calls `mmu_notifier_release()` before freeing mappings.
- Risks: concurrency model is complex by design. `invalidate_seq` has odd/even semantics; interval insertion/removal can be deferred while invalidation is active; unregister/release ordering relies on SRCU plus `mm_count/mm_users` lifetimes. Misusing blockable vs non-blockable invalidate callbacks can cause `-EAGAIN` paths.
- Study notes: the long comment above `mn_itree_is_invalidating()` is the core design note. Then follow one path end-to-end: register -> invalidate start/end -> remove. Distinguish notifier refcounting (`users`) from mm lifetime pins (`mmgrab/mmdrop`).
