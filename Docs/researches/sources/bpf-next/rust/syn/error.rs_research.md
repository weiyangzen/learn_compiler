# Research: sources/bpf-next/rust/syn/error.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/error.rs`
- Purpose: Syn’s central parse/diagnostic error type, supporting multiple messages, span preservation, compile-error token emission, iteration, and conversion from lexer errors.
- Important symbols: `Error { messages: Vec<ErrorMessage> }`, `Error::new`, `new_spanned`, `span`, `to_compile_error`, `combine`; internal `ErrorMessage` stores `ThreadBound<SpanRange>` plus text.
- Dependencies/configuration: always depends on `proc_macro2` token/span APIs and `ThreadBound`; `new_spanned` requires `printing`; helper constructors `new_at` and `new2` are feature-gated for parsing/full/derive contexts.
- Integration role: all parsers return `syn::Result<T>`; compile-error rendering is the bridge from AST/parsing failures back to procedural macro diagnostics.
- Risks: only the first message drives `Display` and `span()`, so combined errors need explicit iteration if consumers care about all locations; cross-thread access degrades spans to `Span::call_site()`, trading correctness for `Send + Sync`.
- Study notes: `to_compile_error` manually constructs `::core::compile_error!` token trees with spans attached to punctuation, identifier, and string literal, rather than quoting a macro call.
