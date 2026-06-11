# Research: sources/bpf-next/rust/syn/meta.rs

Source group: `group-004176-14ada6b995c3`
Grouped report: `Docs/researches/groups/group-004176-14ada6b995c3_research.md`

## `sources/bpf-next/rust/syn/meta.rs`
- Purpose: provides high-level helpers for parsing conventional structured attribute syntax such as `#[attr(flag, key = "value", list(...))]`.
- Important symbols: `parser(...) -> impl Parser<Output=()>`, `ParseNestedMeta<'a> { path, input }`, `ParseNestedMeta::value`, `parse_nested_meta`, `ParseNestedMeta::parse_nested_meta`, and `ParseNestedMeta::error`.
- Parsing model: `parse_nested_meta` repeatedly parses a keyword-like path plus comma separators; nested list syntax is handled by descending into a parenthesized substream; `parse_meta_path` intentionally accepts keywords as path segments via `Ident::parse_any`.
- Diagnostics: `ParseNestedMeta::error` spans from the property path start through the most recently consumed token, which is better for “parsed-but-rejected value” cases than a generic point error.
- Dependencies: uses `Error`, `ext::IdentExt`, `Lit` for rejecting literal-starting paths, `ParseStream`/`Parser`, `Path` and `PathSegment`, `Punctuated`, and `proc_macro2::Ident`.
- Integration role: supports attribute macros and `Attribute::parse_nested_meta` workflows described in docs; it is a user-facing ergonomic layer over raw parse streams rather than a core AST node module.
- Risks: docs explicitly warn that `syn::meta::parser` is appropriate for `proc_macro_attribute` argument streams, but can yield worse delimiter spans elsewhere; callers should prefer `Attribute::parse_nested_meta` when they already have an `Attribute`.
- Study notes: this file parses only the “structured attribute convention”, not arbitrary tokens inside attribute parentheses. For cases like `repr(align(32))`, callers may need to drop down to manual parsing from `meta.input`.
