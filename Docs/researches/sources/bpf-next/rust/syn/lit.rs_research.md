# Research: sources/bpf-next/rust/syn/lit.rs

Source group: `group-004176-14ada6b995c3`
Grouped report: `Docs/researches/groups/group-004176-14ada6b995c3_research.md`

## `sources/bpf-next/rust/syn/lit.rs`
- Purpose: implements literal AST nodes, construction, value decoding, parsing, printing, extra traits, and the low-level literal text parsers used to interpret proc-macro literal tokens.
- Important symbols: `Lit` enum with variants for strings, byte strings, C strings, byte, char, int, float, bool, and `Verbatim`; backing storage types `LitRepr`, `LitIntRepr`, `LitFloatRepr`; public APIs like `LitStr::parse`, `LitInt::base10_parse`, `suffix`, `span`, `token`.
- Parsing model: high-level `Parse` impls classify raw `Literal`/ident/punct tokens into typed literals, including support for negative numeric literals via `parse_negative_lit`; token peeking is integrated through `impl Token for Lit*`.
- Value decoding: inner `value` module parses cooked/raw strings, byte strings, C strings, chars, ints, and floats from literal text, including escape handling, underscore stripping, base conversion via `BigInt`, and suffix extraction.
- Printing/integration: printing mostly re-emits stored proc-macro literals directly; `LitStr::parse_with` reparses the literal contents as a token stream with respanned tokens, which is important for attribute/meta subparsing with useful diagnostics.
- Dependencies: relies on `proc_macro2::{Literal, Ident, Span, TokenStream, TokenTree}`, `crate::parse`, `crate::bigint::BigInt`, `crate::ident::xid_ok`, `quote`, `std::ffi::{CStr, CString}`, and feature-gated lookahead/token plumbing.
- Risks: many constructors and low-level parsers panic on invalid literal text because they assume rustc/proc-macro literals are already lexically valid; callers should prefer fallible parse paths when handling arbitrary strings. `Lit::new` also panics on unrecognized literal spelling.
- Study notes: the `value` module is the semantic core; if studying numeric normalization or string escape policy, read `parse_lit_int`, `parse_lit_float`, `parse_lit_str_*`, and `backslash_u` carefully. C-string handling explicitly rejects embedded nul values in cooked escapes.
