# Research: sources/bpf-next/rust/syn/lookahead.rs

Source group: `group-004176-14ada6b995c3`
Grouped report: `Docs/researches/groups/group-004176-14ada6b995c3_research.md`

## `sources/bpf-next/rust/syn/lookahead.rs`
- Purpose: provides Syn’s structured single-token lookahead facility and error synthesis for parsers.
- Important symbols: `Lookahead1<'a>` stores parse scope, current cursor, and the set of failed token comparisons; `Peek` is the sealed trait exposed through `input.lookahead1().peek(...)`; `End` is a pseudo-token for EOF detection.
- Error behavior: `Lookahead1::error` turns accumulated failed peeks into helpful messages like `expected X`, `expected X or Y`, or `expected one of: ...`, with delimiter-aware rewriting of the placeholder close token for nested parse scopes.
- Dependencies: uses `buffer::Cursor`, `error::{Error, new_at}`, `token::{Token, CustomToken}`, `span::IntoSpans`, `proc_macro2::{Delimiter, Span}`, and sealing infrastructure.
- Integration role: heavily used throughout parsing modules such as `item.rs` and `op.rs` to keep dispatch code readable while producing better diagnostics than hand-written `unexpected token` errors.
- Risks: a `Lookahead1` snapshot does not advance with the parse stream; misuse after consuming tokens can produce stale expectations. It only tracks token classes explicitly peeked against that object.
- Study notes: the generic `impl<F: Copy + FnOnce(TokenMarker) -> T, T: Token> Peek` is what enables peeking hidden constructors like `Lifetime` and `LitStr` without exposing real token values.
