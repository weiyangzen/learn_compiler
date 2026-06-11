# Research: sources/bpf-next/rust/syn/discouraged.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/discouraged.rs`
- Purpose: exposes niche parsing extensions that Syn discourages for general use: speculative parse-stream commit (`Speculative`) and delimiter-agnostic group parsing (`AnyDelimiter`).
- Important symbols: `Speculative::advance_to` commits a forked `ParseBuffer` back into its parent; `AnyDelimiter::parse_any_delimiter` returns `(Delimiter, DelimSpan, ParseBuffer)` for visible or invisible groups.
- Dependencies/configuration: uses `Cursor`, `ParseBuffer`, `Unexpected`, `inner_unexpected`, `Delimiter`, `DelimSpan`, `Rc<Cell<_>>`, and `mem::transmute`.
- Integration role: used by ambiguous grammar handling elsewhere in Syn, especially when a parse must “try, then commit” without reparsing tokens.
- Risks: `advance_to` panics if the fork was not derived from the same stream scope; error propagation is intentionally subtle, rewiring `unexpected` chains so speculative parses do not leak incorrect top-level errors; it uses `unsafe` cursor lifetime transmute tied to ParseBuffer internals.
- Study notes: the long docs are operational guidance, not just API docs; they explain why speculative parsing hurts diagnostics even when it helps accept ambiguous grammar.
