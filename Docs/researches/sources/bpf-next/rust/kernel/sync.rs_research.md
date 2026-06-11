# Research: sources/bpf-next/rust/kernel/sync.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/sync.rs`
- Purpose: synchronization module root that re-exports lock, refcount, RCU, completion, and related primitives, plus lockdep key support.
- Important symbols: reexports (`Arc`, `ARef`, `Completion`, `Mutex`, `SpinLock`, etc.), `LockClassKey`, `static_lock_class!`, and `optional_name!`.
- Integration/risk/study notes: `LockClassKey` wraps `lockdep_register_key` / `lockdep_unregister_key` and requires pinning because lockdep stores raw addresses. Static keys must never be dropped; dynamic keys need normal pinned-drop lifecycle.
