# Research: sources/bpf-next/rust/quote/spanned.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/quote/spanned.rs`
- Purpose: hidden `Spanned` trait used mainly by `syn`, exposing `__span()` for `Span`, `DelimSpan`, and any `ToTokens` type by joining its emitted token spans.
- Integration: depends on `proc_macro2::extra::DelimSpan`, `Span`, `TokenStream`, and `ToTokens`; `join_spans` collapses a stream to first/last span or `call_site` if empty.
- Risks / study notes: span joining is best-effort and may fail back to the first token if `join` returns `None`; useful for diagnostics, but precision depends on tokenization and span join support.
