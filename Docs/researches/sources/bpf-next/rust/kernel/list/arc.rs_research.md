# Research: sources/bpf-next/rust/kernel/list/arc.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/list/arc.rs`
- Purpose: defines `ListArc<T, ID>`, the unique refcounted capability that owns a node’s list-link permission, plus tracking traits/macros (`ListArcSafe`, `TryNewListArc`, `impl_list_arc_safe!`) and the `AtomicTracker` implementation.
- Important symbols: conversions from `UniqueArc`/`Pin<UniqueArc>` establish tracking before transmuting to `ListArc`; `pair_from_unique` supports two disjoint IDs; `try_from_arc*` relies on `TryNewListArc`; `into_raw`/`from_raw` preserve “tracking thinks a ListArc exists”.
- Dependencies/integration: built on `Arc`, `UniqueArc`, pinning, atomic flags, and compile-time ID separation; this is the ownership primitive that makes `list.rs`’s intrusive aliasing rules workable.
- Risks/study notes: all `transmute_*` paths are correctness-critical and assume tracking state matches reality; the design tolerates false positives in tracking but never false negatives; `AtomicTracker` uses acquire/release ordering so destruction of an older `ListArc` happens-before creation of a new one.
