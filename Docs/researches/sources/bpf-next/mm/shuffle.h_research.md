# Research: sources/bpf-next/mm/shuffle.h

Source group: `group-004016-c6160793c0a7`
Grouped report: `Docs/researches/groups/group-004016-c6160793c0a7_research.md`

## `sources/bpf-next/mm/shuffle.h`
- Purpose: public interface for page allocator shuffling, with static-key gating and no-op fallbacks when `CONFIG_SHUFFLE_PAGE_ALLOCATOR` is off.
- Important symbols: `SHUFFLE_ORDER`, `DECLARE_STATIC_KEY_FALSE(page_alloc_shuffle_key)`, wrappers `shuffle_free_memory()`, `shuffle_zone()`, `is_shuffle_order()`, and fallback `shuffle_pick_tail()`.
- Dependencies and integration: included by allocator code that wants shuffle-aware behavior without paying runtime cost when disabled. The wrappers centralize the static-branch check.
- Risks: behavior changes are entirely compile/config/runtime-key dependent; callers must not assume shuffling exists just because the header is present.
- Study notes: `SHUFFLE_ORDER` is `MAX_PAGE_ORDER`, so this feature targets high-order free-list organization rather than arbitrary page movement.
