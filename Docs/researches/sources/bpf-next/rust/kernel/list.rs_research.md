# Research: sources/bpf-next/rust/kernel/list.rs

Source group: `group-004165-c26eaf83af98`
Grouped report: `Docs/researches/groups/group-004165-c26eaf83af98_research.md`

## `sources/bpf-next/rust/kernel/list.rs`
- Purpose: intrusive linked-list implementation built around unique `ListArc<T, ID>` ownership of per-node link state, with safe-ish APIs for push/pop, cursor editing, iteration, and list concatenation.
- Important symbols: `List<T, ID>`, unsafe trait `ListItem<ID>`, intrusive link holders `ListLinks` and `ListLinksSelfPtr`, read iterator `Iter`, mutating `Cursor`, and `CursorPeek`; examples show both concrete types and trait-object lists.
- Dependencies/integration: depends on `ListArc`, `ArcBorrow`, `Opaque`, pin-init, and helper macros from submodules; it is designed to integrate with refcounted kernel objects that need intrusive membership without separate allocation.
- Risks/study notes: soundness rests on `ListItem`’s alternation rules for `prepare_to_insert`/`post_remove` and on exclusive ownership of link fields by exactly one `ListArc`; `remove(&mut self, item: &T)` is marked unsafe and warns about misuse with `mem::take`; strict-provenance concerns are explicitly handled in pointer rewrites.
