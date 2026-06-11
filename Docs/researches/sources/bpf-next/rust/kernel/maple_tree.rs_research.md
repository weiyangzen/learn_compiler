# Research: sources/bpf-next/rust/kernel/maple_tree.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/maple_tree.rs`
- Purpose: Rust wrapper for Linux maple trees, with `MapleTree<T>` for non-overlapping ranges, `MapleTreeAlloc<T>` for allocator-style placement, lock guard support, and `MaState` iteration.
- Important symbols: `insert`/`insert_range`, `erase`, `lock`, `MapleGuard::load`, `MaState::find`, plus error wrappers `InsertError{Kind}` and `AllocError{Kind}`; `to_maple_range` converts Rust `RangeBounds` into inclusive kernel bounds.
- Dependencies/integration: depends on `ForeignOwnable` to move owned Rust values into/out of C tree storage, `Opaque<bindings::maple_tree>`, spinlocks, and raw maple APIs such as `mtree_insert_range`, `mtree_alloc_range`, and `mas_find`.
- Risks/study notes: drop walks the tree and frees Rust-owned entries before `mtree_destroy`; `free_all_entries` deliberately destroys payloads without removing nodes and is only valid during teardown; range conversion is easy to misuse because exclusive bounds and empty ranges can fail with `InvalidRequest`.
