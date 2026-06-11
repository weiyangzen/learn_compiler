# Research: sources/bpf-next/rust/kernel/id_pool.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/id_pool.rs`
- Purpose: dynamic ID allocator backed by `BitmapVec`, with explicit grow/shrink request phases to support lock-dropping around allocation.
- Important symbols: `IdPool`, `ReallocRequest`, `PoolResizer`, `UnusedId`; methods `find_unused_id`, `grow_request/grow`, `shrink_request/shrink`, `release_id`.
- Dependencies/integration: built directly on `bitmap::BitmapVec` and allocation flags; intended for callers that need precise reallocation timing under locks.
- Risks/study notes: grow/shrink are deliberately revalidated because the bitmap may change while locks are dropped; `UnusedId` is a reservation object and only marks the bit on `acquire`; capacity never shrinks below `BitmapVec::MAX_INLINE_LEN`.
