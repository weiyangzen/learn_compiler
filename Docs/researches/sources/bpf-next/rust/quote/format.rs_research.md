# Research: sources/bpf-next/rust/quote/format.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/quote/format.rs`
- Purpose: defines `format_ident!` and hidden `format_ident_impl!`, building `proc_macro2::Ident` from `format!`-style syntax plus optional `span = ...` override.
- Integration: relies on `quote::__private::IdentFragmentAdapter`, `mk_ident`, and `Span`; first identifier-like argument donates span unless explicitly overridden.
- Risks / study notes: resulting string must still be a valid identifier and may panic otherwise; raw identifier handling is delegated to runtime helpers, so this macro is more about argument rewriting and span capture than token emission.
