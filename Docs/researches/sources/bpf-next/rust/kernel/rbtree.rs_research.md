# Research: sources/bpf-next/rust/kernel/rbtree.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/rbtree.rs`
- Purpose: safe-ish Rust wrapper over kernel C red-black trees for owned `(K, V)` storage, with insertion/replacement, lookup, removal, iterators, entry API, and bidirectional cursors.
- Important symbols: `RBTree<K,V>`, `RBTreeNodeReservation`, `RBTreeNode`, `Entry`/`VacantEntry`/`OccupiedEntry`, `Cursor`/`CursorMut`, `Iter`/`IterMut`, internal `Node<K,V>` and `RawVacantEntry`; key operations are built on `bindings::rb_*`, `container_of!`, `KBox`, `Flags`, and `K: Ord`.
- Integration/risk/study notes: integration is tightly coupled to Linux `rb_node` layout and ownership handoff between Rust and C links; most correctness lives in unsafe invariants around node provenance, cursor validity after erase/replace, and not mutating keys in-place. Study `raw_entry`, `find_best_match`, `Drop`, and cursor removal paths first.
