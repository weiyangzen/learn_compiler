# Research: sources/bpf-next/rust/syn/verbatim.rs

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/rust/syn/verbatim.rs`
Provides `verbatim::between(begin, end)`, which reconstructs a `TokenStream` spanning two parse cursors in the same token buffer. It is used when Syn intentionally preserves uninterpreted syntax, especially across transparent `Delimiter::None` groups, and depends on `ParseStream`, `proc_macro2`, and internal buffer ordering helpers. Its integration role is to make `Type::Verbatim` and similar fallbacks lossless enough for re-emission. Risk is correctness around cursor bounds and invisible groups: it panics if the end lands inside a real delimited group, so callers must pass parser-consistent boundaries.
