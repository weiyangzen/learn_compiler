# Research: sources/bpf-next/include/linux/lru_cache.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lru_cache.h`
- Purpose: DRBD-origin active-set/LRU tracking framework for persistent activity logs and related region-label bookkeeping.
- Important symbols: `struct lc_element`, `struct lru_cache`, flag bits (`LC_DIRTY`, `LC_LOCKED`, `LC_STARVING`, etc.), creation/reset/destroy/get/put APIs, transaction lock helpers, and seq-file dump functions.
- Dependencies/integration: built on `list`, `hlist`, slab caches, bitops, and seq_file; designed for callers that separately persist set transitions.
- Risks/study notes: semantics are not a generic cache but an indexed active-set tracker with pending-change journaling; starvation and transaction-lock flags are part of correctness, not just stats.
