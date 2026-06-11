# Research: sources/bpf-next/rust/syn/lifetime.rs

Source group: `group-004176-14ada6b995c3`
Grouped report: `Docs/researches/groups/group-004176-14ada6b995c3_research.md`

## `sources/bpf-next/rust/syn/lifetime.rs`
- Purpose: defines Syn’s `Lifetime` token-level AST node, including validation, ordering/hash semantics, parse support, and token printing.
- Important symbols: `Lifetime { apostrophe: Span, ident: Ident }`; `Lifetime::new` validates Rust lifetime naming rules; `span` joins apostrophe and identifier spans; `set_span` rewrites both pieces.
- Semantics: equality, ordering, and hashing are based only on `ident`, not full span, which is appropriate for syntax identity but not source-location identity.
- Parsing/printing: `Parse for Lifetime` consumes a lifetime token directly from the cursor; `ToTokens` reconstructs it as a joint apostrophe punctuation plus identifier, preserving span data.
- Dependencies: uses `proc_macro2::{Ident, Span}`, `crate::ident::xid_ok` for validation, `lookahead` for hidden peek token exposure under parsing, and `quote` for printing.
- Integration role: used broadly in generics, receivers, reference types, and anywhere lifetimes appear in the AST; the hidden `pub_if_not_doc` constructor supports lookahead-based parsing APIs.
- Risks: `Lifetime::new` panics on invalid input instead of returning `Result`; callers constructing user-derived lifetimes must validate before using it if panics are undesirable.
- Study notes: this is a good example of Syn’s pattern of small syntax nodes carrying explicit span components rather than only string data.
