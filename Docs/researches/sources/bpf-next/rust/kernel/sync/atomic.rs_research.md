# Research: sources/bpf-next/rust/kernel/sync/atomic.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/sync/atomic.rs`
- Purpose: main LKMM-oriented atomic API, exposing typed atomics, order markers, RMW operations, pointer/raw helpers, and `AtomicFlag`.
- Important symbols: `Atomic<T>`, unsafe traits `AtomicType` and `AtomicAdd`, helpers `atomic_load`/`atomic_store`/`xchg`/`cmpxchg`, and wrapper `AtomicFlag`; operation availability is trait-gated by internal atomic op traits.
- Integration/risk/study notes: explicitly avoids Rust std atomics in favor of Linux semantics and C-compatible access. Soundness depends on round-trip transmutability between `T` and `T::Repr`, plus LKMM race rules when using `from_ptr`. The architecture-specific `Flag` layout is a notable compatibility hack.
