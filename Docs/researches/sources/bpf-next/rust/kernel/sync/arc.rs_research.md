# Research: sources/bpf-next/rust/kernel/sync/arc.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/sync/arc.rs`
- Purpose: kernel-native `Arc`/`UniqueArc`/`ArcBorrow` built on kernel `Refcount` and `KBox`, without weak refs and with pinned object semantics.
- Important symbols: `Arc<T>`, `ArcInner<T>`, `UniqueArc<T>`, `ArcBorrow<'a, T>`, `into_raw`/`from_raw`, `into_unique_or_drop`, `ForeignOwnable` impls, in-place init traits, and conversions between owned/borrowed forms.
- Integration/risk/study notes: core dependency is kernel `Refcount`; correctness depends on `ArcInner::container_of` layout math for DSTs and on never fabricating mutable access except via uniqueness. `into_unique_or_drop` is a notable optimization path that consumes one ref and succeeds only when it was the last one.
