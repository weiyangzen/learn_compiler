# Research: sources/bpf-next/rust/proc-macro2/fallback.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/proc-macro2/fallback.rs`
Large fallback implementation of proc-macro2 token/spans/lexing for environments where compiler proc-macro APIs are unavailable or forced off; key types are fallback `TokenStream`, `Group`, `Ident`, `Literal`, `Span`, `LexError`, and thread-local `SOURCE_MAP`. It integrates as the non-compiler backend for parsing, formatting, span bookkeeping, and proc-macro interop, with notable risks around heavy conditional compilation, panic-based validation paths, thread-local span state, and the complexity of preserving token-stream/display semantics without rustc’s native implementation.
