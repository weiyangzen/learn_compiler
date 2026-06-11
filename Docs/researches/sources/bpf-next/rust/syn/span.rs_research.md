# Research: sources/bpf-next/rust/syn/span.rs

Source group: `group-004177-f93d663430e1`
Grouped report: `Docs/researches/groups/group-004177-f93d663430e1_research.md`

## `sources/bpf-next/rust/syn/span.rs`
- Defines hidden trait `IntoSpans<S>` used to normalize user-provided span inputs into the exact storage shape required by token structs.
- Provides conversions from `Span` into `Span`, `[Span;1]`, `[Span;2]`, `[Span;3]`, and `DelimSpan`, plus identity impls for the arrays and `DelimSpan`.
- `Span -> DelimSpan` is synthesized by creating a `Delimiter::None` group and reading its `delim_span()`.
- Integration role is constructor ergonomics for generated token types in `token.rs`.
- Risks/study notes: span conversion is structural rather than semantic; punctuation tokens assume fixed-length span arrays matching token character count.
