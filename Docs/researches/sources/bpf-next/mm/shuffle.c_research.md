# Research: sources/bpf-next/mm/shuffle.c

Source group: `group-004016-c6160793c0a7`
Grouped report: `Docs/researches/groups/group-004016-c6160793c0a7_research.md`

## `sources/bpf-next/mm/shuffle.c`
- Purpose: optional page allocator hardening that randomizes eligible free-list ordering and provides a low-cost random tail/head choice helper.
- Important symbols: static key `page_alloc_shuffle_key`, boot/module param handler `shuffle_param_set`, `__shuffle_zone()`, `__shuffle_free_memory()`, `shuffle_valid_page()`, and `shuffle_pick_tail()`.
- Dependencies and integration: works on buddy free lists under zone lock, depends on `shuffle.h` wrappers and a static branch so the feature can be compiled in but inactive. `shuffle_pick_tail()` is a lightweight bit-consumer used by allocation/free-list placement logic elsewhere.
- Risks: the shuffle is explicitly best-effort, not unbiased cryptographic randomization. It only swaps free buddy pages of the same order and migratetype, and runs under zone locking with periodic unlock/resched windows; behavior is safe but approximate.
- Study notes: `__shuffle_zone()` performs a Fisher-Yates-like sweep over PFNs aligned to `SHUFFLE_ORDER`, retrying a bounded number of times to find a valid swap peer.
