# Research: sources/bpf-next/rust/syn/export.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/export.rs`
- Purpose: hidden reexport hub used by Syn macros to refer to std/proc-macro/quote items through `$crate::__private`-style stable paths.
- Important symbols: hidden aliases for `Clone`, `Eq`, `Default`, `Hash`, `Span`, `TokenStream2`, `IntoSpans`, parse/print punctuation helpers, `CustomToken`, and `quote::{ToTokens, TokenStreamExt}` when enabled.
- Dependencies/configuration: extensive feature gating for `parsing`, `printing`, `proc-macro`, and `parsing+printing`; also defines primitive aliases `bool` and `str`.
- Integration role: decouples declarative macros like `custom_punctuation!` from external crate paths and feature combinations, letting generated code compile consistently inside Syn consumers.
- Risks: this file is effectively part of Syn’s macro ABI even though it is hidden; renaming or removing items would break macro expansions across the crate.
- Study notes: the trailing `private(pub(crate) ())` marker suggests a pattern for sealing or namespacing internals exposed only for macro expansion.
