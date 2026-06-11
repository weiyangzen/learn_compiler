# Research: sources/bpf-next/rust/syn/parse.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/parse.rs`
- Central parsing layer for Syn: defines `Parse`, `Parser`, `ParseStream = &ParseBuffer`, `ParseBuffer`, `StepCursor`, and `Nothing`, plus blanket `Parse` impls for `Box<T>`, `Option<T>`, `TokenStream`, `TokenTree`, `Group`, `Punct`, and `Literal`.
- `ParseBuffer` wraps a `Cursor` from `buffer::TokenBuffer`, exposes high-level helpers (`parse`, `call`, `peek/peek2/peek3`, `parse_terminated`, `lookahead1`, `fork`, `step`, `span`, `cursor`), and tracks unmatched delimiters through `Unexpected`.
- Important implementation detail: lifetime variance is managed with `Cell<Cursor<'static>>` plus `PhantomData`, and `step`/`advance_step_cursor` rely on `unsafe mem::transmute` with explicit proof comments. This is ABI-critical internal machinery.
- `Parser for F where F: FnOnce(ParseStream) -> Result<T>` is the main integration point for `syn::parse*`, `parse_macro_input!`, and `parse_quote!`; it buffers tokens, runs the parser, then rejects leftover or unexpected delimiter content.
- Risks/study notes: speculative parsing is cheap only if bounded; `fork` intentionally isolates unexpected-token tracking; delimiter diagnostics are deferred via `Drop`; the unsafe lifetime casts are correctness-sensitive and worth studying alongside `Cursor` semantics.
