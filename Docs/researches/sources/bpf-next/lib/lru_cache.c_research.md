# Research: sources/bpf-next/lib/lru_cache.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/lru_cache.c`
- Purpose: generic LRU cache / active-set tracker with explicit transaction semantics for changing which labeled elements are resident.
- Important symbols/configuration: `lc_create()`, `lc_destroy()`, `lc_reset()`, `lc_get()`, `lc_get_cumulative()`, `lc_try_get()`, `lc_put()`, `lc_del()`, `lc_committed()`, `lc_try_lock()`, internal flags `LC_LOCKED`, `LC_DIRTY`, `LC_STARVING`, `LC_PARANOIA`.
- Dependencies/integration: uses kmem caches, hlist hash buckets, separate `in_use` / `lru` / `free` / `to_be_changed` lists, and expects caller-side serialization beyond the internal paranoia checks.
- Risks/study notes: `lc_get()` may return an element whose current `lc_number` is different from the requested label because it has been reserved for a pending transaction; callers must inspect `lc_number`/`lc_new_number` and later call `lc_committed()`. The API is powerful but easy to misuse without understanding the dirty/starving transaction model.
