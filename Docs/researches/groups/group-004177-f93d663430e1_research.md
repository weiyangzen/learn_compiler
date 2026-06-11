## `sources/bpf-next/rust/syn/parse.rs`
- Central parsing layer for Syn: defines `Parse`, `Parser`, `ParseStream = &ParseBuffer`, `ParseBuffer`, `StepCursor`, and `Nothing`, plus blanket `Parse` impls for `Box<T>`, `Option<T>`, `TokenStream`, `TokenTree`, `Group`, `Punct`, and `Literal`.
- `ParseBuffer` wraps a `Cursor` from `buffer::TokenBuffer`, exposes high-level helpers (`parse`, `call`, `peek/peek2/peek3`, `parse_terminated`, `lookahead1`, `fork`, `step`, `span`, `cursor`), and tracks unmatched delimiters through `Unexpected`.
- Important implementation detail: lifetime variance is managed with `Cell<Cursor<'static>>` plus `PhantomData`, and `step`/`advance_step_cursor` rely on `unsafe mem::transmute` with explicit proof comments. This is ABI-critical internal machinery.
- `Parser for F where F: FnOnce(ParseStream) -> Result<T>` is the main integration point for `syn::parse*`, `parse_macro_input!`, and `parse_quote!`; it buffers tokens, runs the parser, then rejects leftover or unexpected delimiter content.
- Risks/study notes: speculative parsing is cheap only if bounded; `fork` intentionally isolates unexpected-token tracking; delimiter diagnostics are deferred via `Drop`; the unsafe lifetime casts are correctness-sensitive and worth studying alongside `Cursor` semantics.

## `sources/bpf-next/rust/syn/parse_macro_input.rs`
- Exports `parse_macro_input!`, the proc-macro entry helper that parses an incoming `proc_macro::TokenStream` and returns a compile-error token stream on failure.
- Supports three forms: `($ts as Type)`, `($ts with parser_path)`, and `($ts)` as shorthand for inferred type.
- Depends on `crate::parse::<T>` and `crate::parse::Parser::parse`, and on `err.to_compile_error()` for error materialization.
- Integration role is purely ergonomic and control-flow oriented: it turns parse failures into early `return proc_macro::TokenStream`.
- Study note: the macro assumes use inside a function returning `proc_macro::TokenStream`; it is a thin wrapper, not a new parsing mechanism.

## `sources/bpf-next/rust/syn/parse_quote.rs`
- Provides `parse_quote!` and `parse_quote_spanned!`, which combine `quote!`/`quote_spanned!` with parsing and panic on invalid generated syntax.
- Defines hidden `parse<T: ParseQuote>` and the `ParseQuote` trait; blanket impl delegates to `Parse`, then extra impls widen support to types that do not implement `Parse` directly.
- Special-case parsers here include `Attribute`, `Vec<Attribute>`, `Field`, `Pat`, `Box<Pat>`, `Punctuated<T, P>`, `Vec<Stmt>`, and `Vec<Arm>`, gated by `full`/`derive` features.
- Integrates printing and parsing subsystems: macro expansion produces `proc_macro2::TokenStream`, then `Parser::parse2` parses it.
- Risks/study notes: failures panic instead of returning `Result`; `Field` parsing contains ad hoc named-vs-unnamed detection (`Ident` + `:` but not `::`); feature gates materially change supported targets.

## `sources/bpf-next/rust/syn/pat.rs`
- Defines the pattern AST: `Pat` plus structs like `PatIdent`, `PatOr`, `PatParen`, `PatReference`, `PatRest`, `PatSlice`, `PatStruct`, `PatTuple`, `PatTupleStruct`, `PatType`, `PatWild`, and `FieldPat`.
- Reuses expression AST variants for several pattern forms via type aliases (`PatConst`, `PatLit`, `PatMacro`, `PatPath`, `PatRange`), showing tight coupling between pattern and expression representation.
- Parsing module implements `Pat::parse_single`, `parse_multi`, and `parse_multi_with_leading_vert`, then a large set of helpers for ambiguous forms: path/macro/struct/range disambiguation, tuple-vs-paren, field shorthand, slice restrictions, and const-block verbatim capture.
- Printing module reconstructs patterns with `ToTokens`, including normalization details like injecting a comma for one-element tuple patterns and inserting a comma before `..` in struct patterns when needed.
- Risks/study notes: this file is ambiguity-heavy; unsupported/legacy syntax is sometimes preserved as `Pat::Verbatim`; `box` patterns are token-preserved rather than strongly typed here; slice parsing explicitly rejects unparenthesized open-ended range patterns.

## `sources/bpf-next/rust/syn/path.rs`
- Defines the path/generic-argument AST: `Path`, `PathSegment`, `PathArguments`, `GenericArgument`, `AngleBracketedGenericArguments`, `AssocType`, `AssocConst`, `Constraint`, `ParenthesizedGenericArguments`, and `QSelf`.
- Key helpers on `Path` are `is_ident`, `get_ident`, and `require_ident`, which encode the exact “single bare identifier” rule including absence of generics and leading `::`.
- Parsing handles standard paths, mod-style paths without generics, qualified paths (`qpath`), turbofish, and generic-argument disambiguation between type args, const args, associated type bindings, associated const bindings, and constraints.
- Printing module reconstructs paths and generic args, with notable behavior: angle-bracketed args are printed with lifetimes before non-lifetimes regardless of original order, and `PathStyle` controls whether turbofish/args are emitted.
- Risks/study notes: `expr_style` changes whether `<...>` is parsed as path arguments; `parse_mod_style` is intentionally stricter than ordinary path parsing; `QSelf.position` is structural and crucial for correct pretty-printing.

## `sources/bpf-next/rust/syn/precedence.rs`
- Encodes operator/expression precedence as an internal enum `Precedence`, used primarily by printing code.
- `of_binop` maps `BinOp` variants to precedence classes; `of(&Expr)` classifies expressions when printing is enabled, with special handling for closures, jump expressions, unary/reference/raw-address, and outer attributes.
- Depends on expression AST, `BinOp`, and under `full` feature many concrete `Expr*` node types.
- Integration role is formatting correctness: printers can decide when parentheses are needed based on `PartialOrd` over enum discriminants.
- Risks/study notes: precedence ordering depends on enum declaration order cast to `u8`; changing variant order is behavior-changing. `Expr::Verbatim` is treated as unambiguous, which is pragmatic but coarse.

## `sources/bpf-next/rust/syn/print.rs`
- Tiny helper module defining `TokensOrDefault<'a, T>( &'a Option<T> )`.
- `ToTokens` impl prints `Some(t)` normally, otherwise prints `T::default()`.
- Used by printers that need a token to exist syntactically even when the AST stores it as `Option`, such as optional `::` in turbofish/QSelf printing.
- Dependency surface is minimal: `proc_macro2::TokenStream` and `quote::ToTokens`.
- Study note: this is small but important for preserving parser/printer round-tripping conventions without sprinkling `unwrap_or_default()` logic everywhere.

## `sources/bpf-next/rust/syn/punctuated.rs`
- Implements `Punctuated<T, P>`, Syn’s core representation for separator-delimited sequences, backed by `inner: Vec<(T, P)>` plus `last: Option<Box<T>>`.
- Exposes sequence operations (`push_value`, `push_punct`, `push`, `insert`, `pop`, `pop_punct`, `trailing_punct`, indexing, iteration) and parser helpers `parse_terminated*` and `parse_separated_nonempty*`.
- Iterator surface is extensive: `Pairs`, `PairsMut`, `IntoPairs`, `IntoIter`, `Iter`, `IterMut`, plus `Pair<T, P>`. The borrowed iterators use trait objects wrapped in `NoDrop`/`TrivialDrop` to erase iterator concrete types without destructor overhead.
- Printing simply serializes `pairs()`. `fold` support exists behind `fold` and `full|derive` features.
- Risks/study notes: structural invariants matter a lot; several mutation APIs panic if punctuation/value ordering is violated. `parse_terminated` consumes to end-of-stream, while `parse_separated_nonempty` stops once the separator is absent, even if more tokens remain.

## `sources/bpf-next/rust/syn/restriction.rs`
- Defines visibility-related AST: `Visibility` (`Public`, `Restricted`, `Inherited`), `VisRestricted`, and placeholder `FieldMutability`.
- Parsing recognizes plain `pub`, restricted `pub(self|super|crate)`, `pub(in path)`, and a special empty none-delimited group emitted by macro `$:vis` matchers to mean inherited visibility.
- Uses speculative parsing (`parse::discouraged::Speculative`) to disambiguate `pub(...)` visibility from tuple-type syntax, especially by requiring the inner restricted form to fully consume the parenthesized content.
- Printing emits restricted visibilities with `PathStyle::Mod`, intentionally suppressing path arguments.
- Risks/study notes: this parser is defensive around ambiguity (`pub (crate::A, crate::B)` should not become restricted visibility); `FieldMutability` is reserved scaffolding and currently non-functional.

## `sources/bpf-next/rust/syn/scan_expr.rs`
- Implements a table-driven expression scanner over `syn::parse::ParseStream`, using state tables of `(Input, Action)` rules rather than recursive AST parsing.
- Inputs include exact keywords/punctuation plus semantic consumers like `ConsumeBinOp`, `ExpectPath`, `ExpectTurbofish`, `ExpectType`, and `CanBeginExpr`; actions switch state, adjust nesting depth, or finish.
- Consumes tokens via `ParseStream::step` and selective `syn` parsers (`ExprPath`, `AngleBracketedGenericArguments`, `Type::without_plus`, `BinOp`, literals, lifetimes).
- Integration role appears to be a lightweight recognizer for “supported expression” shapes, particularly around statement/expression boundary logic or macro parsing.
- Risks/study notes: it is deliberately conservative and returns `unsupported expression` on misses; behavior is encoded in static tables, so subtle grammar changes require synchronized table edits. Depth tracking is only for certain brace-sensitive constructs.

## `sources/bpf-next/rust/syn/sealed.rs`
- Minimal internal sealing module for lookahead: `lookahead::Sealed: Copy`.
- Exists to prevent external implementation of related parsing traits that rely on internal invariants.
- No runtime behavior; purely trait-system scaffolding behind `feature = "parsing"`.
- Integration role is API control.
- Study note: this is a common Syn pattern, paired with public traits that must remain closed for soundness/compatibility.

## `sources/bpf-next/rust/syn/span.rs`
- Defines hidden trait `IntoSpans<S>` used to normalize user-provided span inputs into the exact storage shape required by token structs.
- Provides conversions from `Span` into `Span`, `[Span;1]`, `[Span;2]`, `[Span;3]`, and `DelimSpan`, plus identity impls for the arrays and `DelimSpan`.
- `Span -> DelimSpan` is synthesized by creating a `Delimiter::None` group and reading its `delim_span()`.
- Integration role is constructor ergonomics for generated token types in `token.rs`.
- Risks/study notes: span conversion is structural rather than semantic; punctuation tokens assume fixed-length span arrays matching token character count.

## `sources/bpf-next/rust/syn/spanned.rs`
- Defines public trait `Spanned` for obtaining a `proc_macro2::Span` covering a syntax-tree node, with a blanket impl for anything implementing `quote::spanned::Spanned`.
- Sealed internally so the trait surface stays controlled; `crate::QSelf` is explicitly included under `full|derive`.
- Most behavior is delegated to quote’s hidden `__span()` machinery rather than implemented here directly.
- Integration role is diagnostics: downstream macros can anchor generated code or errors to AST nodes.
- Study note: docs explicitly call out that complete joined spans depend on nightly `proc_macro::Span::join`; on stable, span quality may collapse to first-token coverage.

## `sources/bpf-next/rust/syn/stmt.rs`
- Defines statement/block AST: `Block`, `Stmt`, `Local`, `LocalInit`, `StmtMacro`.
- Parsing logic is heuristic-rich: `Block::parse_within` handles repeated bare semicolons, `parse_stmt` distinguishes local/item/expr/macro using lookahead, and `stmt_local` supports typed patterns plus `let ... else`.
- `stmt_expr` parses an expression, then reattaches outer attributes onto the leftmost legal expression node by walking through assign/binary/cast nesting before deciding semicolon requirements.
- Printing uses expression-specific fixup/classification helpers to preserve precedence and statement semicolon rules.
- Risks/study notes: this is a core ambiguity boundary. Item-vs-expression detection relies on many token predicates; macro statements are split between brace-delimited “statement macro” handling and expression macros; semicolon enforcement depends on external `classify::*` helpers.

## `sources/bpf-next/rust/syn/thread.rs`
- Defines `ThreadBound<T>`, a wrapper that records the constructing `ThreadId` and exposes `get()` only on that same thread.
- Unsafely implements `Sync` for all `T` and `Send` for `T: Copy`, with comments explaining the intended invariants around drop locality and lack of interior mutability.
- `Debug` reveals the inner value only on the originating thread; otherwise prints `"unknown"`.
- Integration role is safe-ish cross-thread storage of thread-affine values while preserving runtime access checks.
- Risks/study notes: safety arguments depend on current Rust properties (`Copy` implying no `Drop`, interior mutability requiring `UnsafeCell`). The comments explicitly note these assumptions may need revisiting if the language evolves.

## `sources/bpf-next/rust/syn/token.rs`
- Defines Syn’s token model: sealed `Token` trait, low-level token impls (`Punct`, `Literal`, `TokenTree`, `proc_macro2::Group`, `Lifetime`), generated keyword/punctuation/delimiter structs, special `Underscore` and none-delimited `Group`, and the public `Token!` macro.
- Heavy macro generation (`define_keywords!`, `define_punctuation!`, `define_delimiters!`) creates constructors, defaults, trait impls, parsing, peeking, printing, and span storage conventions. Punctuation structs store one span per character; single-span tokens deref to `WithSpan`.
- Hidden parsing helpers implement exact keyword/punctuation matching using `ParseStream::step` and `Cursor`, respecting joint punctuation spacing for multi-char operators. Hidden printing helpers rebuild `TokenStream` with preserved spans.
- Integration role is foundational: nearly every parser/printer in this subset depends on these token types and `Token!` expansion.
- Risks/study notes: multi-char punctuation matching is spacing-sensitive; `Underscore` is special-cased because it may arrive as ident or punct; delimiter tokens are not parsed via `Parse` here but via surrounding macros elsewhere.

## `sources/bpf-next/rust/syn/tt.rs`
- Provides `TokenTreeHelper<'a>` and `TokenStreamHelper<'a>` for structural `PartialEq`/`Hash` over `proc_macro2` token trees/streams.
- Equality compares groups by delimiter and recursively by contents, punctuation by char plus `Spacing`, literals by `to_string()`, and idents directly; spans are ignored.
- Hashing mirrors the same structure, including explicit delimiter tags and a terminator byte for groups; `TokenStreamHelper` clones streams into `Vec<TokenTree>` before comparing/hashing.
- Integration role is canonicalized token comparison independent of span identity.
- Risks/study notes: literal equality via `to_string()` is textual, not semantic; token-stream helpers allocate/clones eagerly; behavior intentionally treats only visible token structure as significant.
