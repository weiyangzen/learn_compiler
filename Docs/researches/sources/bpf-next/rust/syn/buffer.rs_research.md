# Research: sources/bpf-next/rust/syn/buffer.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/syn/buffer.rs`
- Purpose: implements `TokenBuffer` and cheap-copy `Cursor` over a stably addressed boxed token entry array, enabling efficient multi-pass traversal without cloning `TokenStream`.
- Integration: depends on `proc_macro2` token types plus `Lifetime`; internal `Entry` encodes groups with matching-end offsets and sentinel `End` markers, and `Cursor` exposes token/group/lifetime traversal, span queries, skipping, and stream reconstruction.
- Risks / study notes: this is the unsafe core of Syn; correctness depends on pointer arithmetic, scope sentinels, and transparent handling of `Delimiter::None`, so it is the first file to inspect for parser cursor bugs or ordering/scope anomalies.
