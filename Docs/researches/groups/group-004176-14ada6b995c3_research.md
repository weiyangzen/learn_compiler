## `sources/bpf-next/rust/syn/item.rs`
- Purpose: defines Syn’s AST for Rust items under `full`, plus parse/print implementations for top-level items, `use` trees, foreign items, trait/impl members, function signatures, receivers, variadics, and static mutability.
- Important symbols: `Item` is the umbrella enum with `#[non_exhaustive]` and `Verbatim(TokenStream)` fallback; concrete nodes include `ItemFn`, `ItemImpl`, `ItemTrait`, `ItemUse`, `ForeignItem*`, `TraitItem*`, `ImplItem*`, `Signature`, `FnArg`, `Receiver`, `Variadic`, and `UseTree`.
- Conversions: `From<DeriveInput> for Item` and reverse conversions for `ItemStruct`/`ItemEnum`/`ItemUnion` bridge derive-mode AST and full-item AST.
- Parsing architecture: `parsing::parse_rest_of_item` performs token-driven dispatch with speculative lookahead, handling ambiguities like `extern crate` vs `extern "C"`, trait vs trait alias, macro invocation vs item, and “unsupported but syntactically tolerated” cases by preserving raw tokens as `Verbatim`.
- Key parsing helpers: `FlexibleItemType` centralizes the different `type` syntaxes across item/trait/impl/foreign contexts; `parse_impl`, `parse_signature`, `parse_fn_args`, `parse_use_tree`, and `parse_rest_of_trait` encode most grammar complexity.
- Printing role: `printing` implements `ToTokens` for all item nodes, preserving inner vs outer attrs and Rust-specific ordering such as where-clause placement for structs, traits, impls, and aliases.
- Dependencies: heavily tied to `attr`, `derive`, `expr`, `generics`, `lifetime`, `mac`, `pat`, `path`, `punctuated`, `restriction::Visibility`, `stmt::Block`, `ty`, `token`, `proc_macro2::TokenStream`, and `quote` when printing.
- Integration role: this is the central full-AST entry point re-exported as `syn::Item` and related types from `lib.rs`; other modules depend on these definitions for visitors/folding/printing and for parsing arbitrary Rust source files.
- Risks: many branches intentionally downgrade unsupported or newly evolving syntax to `Verbatim`, so downstream consumers that expect semantic nodes can silently miss constructs; `#[non_exhaustive]` means external matches must keep fallback arms; parsing behavior is feature-sensitive and differs between strict standalone parse impls and permissive internal helpers.
- Study notes: pay attention to places where attrs are parsed separately then reattached via `replace_attrs`; note the special handling of `safe`, negative impls, `try` identifiers, receiver desugaring to `Self`/`&Self`, and permissive parsing of impl functions without bodies for macro DSL compatibility.

## `sources/bpf-next/rust/syn/lib.rs`
- Purpose: crate root, public surface, feature gating, module graph, top-level parsing helpers, and extensive API documentation for procedural macro users.
- Configuration: functionality is aggressively split by features such as `derive`, `full`, `parsing`, `printing`, `visit`, `visit-mut`, `fold`, `clone-impls`, `extra-traits`, and `proc-macro`; module declarations and public re-exports are almost entirely gated on these.
- Important exports: re-exports nearly all user-facing AST types (`Item`, `Expr`, `Type`, `DeriveInput`, `File`, literals, paths, generics, visibility, operators, etc.), plus traversal APIs under generated `gen::{fold, visit, visit_mut}`.
- Top-level parse entry points: `parse`, `parse2`, `parse_str`, and `parse_file`; `parse_file` adds file-specific behavior by stripping BOM and preserving shebang before delegating to `parse_str::<File>`.
- Dependencies/integration: composes the crate from many private modules and generated code, then normalizes them into a stable external namespace; `extern crate self as syn;` helps rustdoc / macro ergonomics.
- ABI/build relevance: crate-wide lints and `html_root_url` are fixed here; `#[cfg_attr(not(check_cfg), allow(unexpected_cfgs))]` and broad `clippy::allow` settings reduce friction across compiler/clippy versions.
- Risks: public availability of many types changes materially with feature sets, so downstream code must align its Cargo features with the APIs it expects; `parse_file` behavior differs intentionally from raw `parse_str::<File>`.
- Study notes: use this file as the index for where a type lives and under which feature it exists; the generated `gen` module is documentation-heavy and explains the intended traversal model better than many implementation files.

## `sources/bpf-next/rust/syn/lifetime.rs`
- Purpose: defines Syn’s `Lifetime` token-level AST node, including validation, ordering/hash semantics, parse support, and token printing.
- Important symbols: `Lifetime { apostrophe: Span, ident: Ident }`; `Lifetime::new` validates Rust lifetime naming rules; `span` joins apostrophe and identifier spans; `set_span` rewrites both pieces.
- Semantics: equality, ordering, and hashing are based only on `ident`, not full span, which is appropriate for syntax identity but not source-location identity.
- Parsing/printing: `Parse for Lifetime` consumes a lifetime token directly from the cursor; `ToTokens` reconstructs it as a joint apostrophe punctuation plus identifier, preserving span data.
- Dependencies: uses `proc_macro2::{Ident, Span}`, `crate::ident::xid_ok` for validation, `lookahead` for hidden peek token exposure under parsing, and `quote` for printing.
- Integration role: used broadly in generics, receivers, reference types, and anywhere lifetimes appear in the AST; the hidden `pub_if_not_doc` constructor supports lookahead-based parsing APIs.
- Risks: `Lifetime::new` panics on invalid input instead of returning `Result`; callers constructing user-derived lifetimes must validate before using it if panics are undesirable.
- Study notes: this is a good example of Syn’s pattern of small syntax nodes carrying explicit span components rather than only string data.

## `sources/bpf-next/rust/syn/lit.rs`
- Purpose: implements literal AST nodes, construction, value decoding, parsing, printing, extra traits, and the low-level literal text parsers used to interpret proc-macro literal tokens.
- Important symbols: `Lit` enum with variants for strings, byte strings, C strings, byte, char, int, float, bool, and `Verbatim`; backing storage types `LitRepr`, `LitIntRepr`, `LitFloatRepr`; public APIs like `LitStr::parse`, `LitInt::base10_parse`, `suffix`, `span`, `token`.
- Parsing model: high-level `Parse` impls classify raw `Literal`/ident/punct tokens into typed literals, including support for negative numeric literals via `parse_negative_lit`; token peeking is integrated through `impl Token for Lit*`.
- Value decoding: inner `value` module parses cooked/raw strings, byte strings, C strings, chars, ints, and floats from literal text, including escape handling, underscore stripping, base conversion via `BigInt`, and suffix extraction.
- Printing/integration: printing mostly re-emits stored proc-macro literals directly; `LitStr::parse_with` reparses the literal contents as a token stream with respanned tokens, which is important for attribute/meta subparsing with useful diagnostics.
- Dependencies: relies on `proc_macro2::{Literal, Ident, Span, TokenStream, TokenTree}`, `crate::parse`, `crate::bigint::BigInt`, `crate::ident::xid_ok`, `quote`, `std::ffi::{CStr, CString}`, and feature-gated lookahead/token plumbing.
- Risks: many constructors and low-level parsers panic on invalid literal text because they assume rustc/proc-macro literals are already lexically valid; callers should prefer fallible parse paths when handling arbitrary strings. `Lit::new` also panics on unrecognized literal spelling.
- Study notes: the `value` module is the semantic core; if studying numeric normalization or string escape policy, read `parse_lit_int`, `parse_lit_float`, `parse_lit_str_*`, and `backslash_u` carefully. C-string handling explicitly rejects embedded nul values in cooked escapes.

## `sources/bpf-next/rust/syn/lookahead.rs`
- Purpose: provides Syn’s structured single-token lookahead facility and error synthesis for parsers.
- Important symbols: `Lookahead1<'a>` stores parse scope, current cursor, and the set of failed token comparisons; `Peek` is the sealed trait exposed through `input.lookahead1().peek(...)`; `End` is a pseudo-token for EOF detection.
- Error behavior: `Lookahead1::error` turns accumulated failed peeks into helpful messages like `expected X`, `expected X or Y`, or `expected one of: ...`, with delimiter-aware rewriting of the placeholder close token for nested parse scopes.
- Dependencies: uses `buffer::Cursor`, `error::{Error, new_at}`, `token::{Token, CustomToken}`, `span::IntoSpans`, `proc_macro2::{Delimiter, Span}`, and sealing infrastructure.
- Integration role: heavily used throughout parsing modules such as `item.rs` and `op.rs` to keep dispatch code readable while producing better diagnostics than hand-written `unexpected token` errors.
- Risks: a `Lookahead1` snapshot does not advance with the parse stream; misuse after consuming tokens can produce stale expectations. It only tracks token classes explicitly peeked against that object.
- Study notes: the generic `impl<F: Copy + FnOnce(TokenMarker) -> T, T: Token> Peek` is what enables peeking hidden constructors like `Lifetime` and `LitStr` without exposing real token values.

## `sources/bpf-next/rust/syn/mac.rs`
- Purpose: defines macro invocation AST and delimiter handling, plus helpers for parsing a macro body as nested syntax.
- Important symbols: `Macro { path, bang_token, delimiter, tokens }` and `MacroDelimiter::{Paren, Brace, Bracket}`; `Macro::parse_body` / `parse_body_with`; `parse_delimiter`.
- Parsing behavior: `parse_delimiter` requires an actual grouped token tree and rejects `Delimiter::None`; `Parse for Macro` uses `Path::parse_mod_style`, then `!`, then captures the grouped token stream without inspecting it.
- Printing behavior: `MacroDelimiter::surround` reconstructs the original delimiter kind/span around the stored inner `TokenStream`; `Macro` printing uses module-style path printing.
- Dependencies: tied to `Path`, token wrapper types `Paren/Brace/Bracket`, `proc_macro2::{TokenStream, TokenTree, Delimiter, extra::DelimSpan}`, `parse::parse_scoped`, and `quote`.
- Integration role: reused in item parsing (`ItemMacro`, macro forms inside traits/impls/extern blocks) and in consumers that need to parse macro bodies after identifying the macro path.
- Risks: `parse_body_with` only scopes diagnostics to the closing delimiter span and does not understand macro-specific grammars by itself; callers must provide the right parser. `Delimiter::None` groups are intentionally unsupported here.
- Study notes: this file is intentionally narrow; most complexity around where macros may appear lives in `item.rs`, while this file focuses on representing and reparsing the `foo!(...)` shape itself.

## `sources/bpf-next/rust/syn/macros.rs`
- Purpose: central macro metaprogramming layer used to declare AST structs/enums, generate `From`/`ToTokens` boilerplate, and smooth feature-gated public/private visibility.
- Important macros: `ast_struct!`, `ast_enum!`, `ast_enum_of_structs!`, `ast_enum_from_struct!`, `generate_to_tokens!`, `pub_if_not_doc!`, `check_keyword_matches!`, and `return_impl_trait!`.
- Feature behavior: `ast_struct!` has a `#full` variant that substitutes a dummy `PhantomData<Span>` struct when `full` is disabled, keeping APIs type-checkable under restricted feature sets; `generate_to_tokens!` only exists under `printing`.
- Integration role: many AST definition files, including `item.rs`, rely on these macros to keep declarations uniform and to automatically synthesize conversions and printing dispatch for enum-of-struct patterns.
- Dependencies: expands to `quote::ToTokens`, `proc_macro2::TokenStream/Span`, and `std::marker::PhantomData` depending on feature set.
- Risks: a lot of public API shape is hidden behind macro expansion, so code readers need to mentally expand these patterns to understand generated impls; the non-`full` placeholder structs are compile-time scaffolding, not meaningful runtime representations.
- Study notes: `pub_if_not_doc!` exists purely to work around rustdoc visibility behavior, and `return_impl_trait!` flips between concrete and `impl Trait` return types depending on `docsrs`.

## `sources/bpf-next/rust/syn/meta.rs`
- Purpose: provides high-level helpers for parsing conventional structured attribute syntax such as `#[attr(flag, key = "value", list(...))]`.
- Important symbols: `parser(...) -> impl Parser<Output=()>`, `ParseNestedMeta<'a> { path, input }`, `ParseNestedMeta::value`, `parse_nested_meta`, `ParseNestedMeta::parse_nested_meta`, and `ParseNestedMeta::error`.
- Parsing model: `parse_nested_meta` repeatedly parses a keyword-like path plus comma separators; nested list syntax is handled by descending into a parenthesized substream; `parse_meta_path` intentionally accepts keywords as path segments via `Ident::parse_any`.
- Diagnostics: `ParseNestedMeta::error` spans from the property path start through the most recently consumed token, which is better for “parsed-but-rejected value” cases than a generic point error.
- Dependencies: uses `Error`, `ext::IdentExt`, `Lit` for rejecting literal-starting paths, `ParseStream`/`Parser`, `Path` and `PathSegment`, `Punctuated`, and `proc_macro2::Ident`.
- Integration role: supports attribute macros and `Attribute::parse_nested_meta` workflows described in docs; it is a user-facing ergonomic layer over raw parse streams rather than a core AST node module.
- Risks: docs explicitly warn that `syn::meta::parser` is appropriate for `proc_macro_attribute` argument streams, but can yield worse delimiter spans elsewhere; callers should prefer `Attribute::parse_nested_meta` when they already have an `Attribute`.
- Study notes: this file parses only the “structured attribute convention”, not arbitrary tokens inside attribute parentheses. For cases like `repr(align(32))`, callers may need to drop down to manual parsing from `meta.input`.

## `sources/bpf-next/rust/syn/op.rs`
- Purpose: defines AST enums for Rust unary and binary operators, with straightforward parse and print support.
- Important symbols: `BinOp` covers arithmetic, logical, bitwise, comparison, and assignment operators; `UnOp` covers dereference, logical not, and negation. Both enums are `#[non_exhaustive]`.
- Parsing behavior: `Parse for BinOp` checks longer/more specific tokens before shorter ones (`+=` before `+`, `<<=` before `<<`, etc.), which is necessary for correct token classification; `UnOp` uses `lookahead1` for error quality.
- Printing behavior: `ToTokens` simply forwards the stored token for each variant.
- Dependencies: uses token wrapper types from `token`, parse traits from `parse`, `quote` for printing, and `lookahead` indirectly through `ParseStream::lookahead1`.
- Integration role: reused throughout expression/type parsing and transformation APIs as the canonical operator representation exported from `lib.rs`.
- Risks: downstream exhaustive matches must keep fallback arms because the enums are non-exhaustive; semantics such as precedence/associativity are not encoded here, only token identity.
- Study notes: this file is intentionally minimal; operator precedence and expression grammar live elsewhere, so treat these enums as leaf syntax tokens rather than semantic operator logic.
