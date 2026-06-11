# Research: sources/bpf-next/rust/proc-macro2/wrapper.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/wrapper.rs`
- Purpose: runtime bridge between compiler-backed `proc_macro` objects and fallback types, defining dual-representation enums for `TokenStream`, `LexError`, `TokenTreeIter`, `Span`, `Group`, `Ident`, and `Literal`.
- Integration: depends on `detection::inside_proc_macro`, fallback types, probe shims, and public token enums; this is the core implementation behind `lib.rs` whenever `wrap_proc_macro` is active, handling conversions, feature downgrades, and deferred token-stream extension via `DeferredTokenStream`.
- Risks / study notes: correctness relies on never mixing compiler and fallback variants, enforced by `mismatch(line!())` panics; study deferred extension, span fallbacks, `no_literal_*`/`no_source_text` cfgs, and toolchain-dependent placeholder returns (`0..0`, `"<token stream>"`, `None`) when debugging behavior differences.
