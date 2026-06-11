## `sources/bpf-next/rust/proc-macro2/lib.rs`
- Purpose: public facade for `proc-macro2`, defining `TokenStream`, `Span`, `TokenTree`, `Group`, `Punct`, `Ident`, `Literal`, `LexError`, and `token_stream::IntoIter`; configuration is heavily `cfg`-gated (`feature = "proc-macro"`, `wrap_proc_macro`, `span_locations`, `procmacro2_semver_exempt`, `super_unstable`) and selects either `fallback` or `wrapper` as `imp`.
- Integration: depends on internal modules `marker`, `parse`, `probe`, `rcvec`, optional `location`, plus `proc_macro`/`std`; acts as the stable API layer above compiler-backed or fallback implementations, preserving hygiene/span behavior across both paths.
- Risks / study notes: many APIs panic or degrade under specific runtimes/toolchains (`Span::unwrap`, literal constructors, unstable span/location methods, negative literal round-tripping, `Delimiter::None` caveats); read this file as API contract and feature matrix, then trace concrete behavior in `wrapper.rs` and `fallback`/`parse.rs`.

## `sources/bpf-next/rust/proc-macro2/location.rs`
- Purpose: defines `LineColumn { line, column }` for span start/end reporting under `span-locations`; implements total ordering by line then column.
- Integration: used by `Span::{start,end}` in `lib.rs`/`wrapper.rs`; only compiled when location support is enabled.
- Risks / study notes: semantics are explicit but easy to misuse (`line` is 1-based, `column` is 0-based UTF-8 character index); this is a minimal value type, so most behavior questions belong upstream in span providers.

## `sources/bpf-next/rust/proc-macro2/marker.rs`
- Purpose: defines zero-sized `ProcMacroAutoTraits(PhantomData<Rc<()>>)` and `MARKER` constant to force proc-macro2 public types to inherit desired auto-trait behavior (`!Send`/`!Sync`-like via `Rc`) while remaining unwind-safe.
- Integration: embedded in `TokenStream`, `Span`, `LexError`, `Ident`, `Literal`, iterator wrappers; optional `Eq`/`PartialEq` derive is cfg-controlled for semver-exempt builds.
- Risks / study notes: this file is central to thread-safety semantics despite having little code; changing the marker type would silently alter auto traits across the crate.

## `sources/bpf-next/rust/proc-macro2/parse.rs`
- Purpose: fallback lexer/parser from source text to `fallback::TokenStream`, with `Cursor`, whitespace/comment skipping, delimiter stack handling, doc-comment desugaring to `#[doc = ...]`, and token parsers for identifiers, punct, literals, strings, chars, ints, floats, and lifetimes.
- Integration: depends on fallback token types/builders plus public `Delimiter`/`Punct`/`Spacing`/`TokenTree`; feeds `TokenStream::from_str` behavior when compiler APIs are unavailable or intentionally bypassed.
- Risks / study notes: many syntax edge cases are manually encoded here (nested block comments, raw string delimiters, escaped newlines, suffix parsing, `'` lifetime disambiguation, special `(/*ERROR*/)` token); this is the main place to study correctness drift against rustc.

## `sources/bpf-next/rust/proc-macro2/probe.rs`
- Purpose: compile-time feature fan-out module that conditionally exposes probe submodules for unstable/stabilized `proc_macro::Span` APIs.
- Integration: imported by `wrapper.rs` to call probed functions instead of hard-linking to compiler APIs that may not exist on a given toolchain.
- Risks / study notes: the file itself is trivial; the real value is understanding which cfgs get set by the build script and how missing probes trigger degraded behavior rather than compile failure.

## `sources/bpf-next/rust/proc-macro2/probe/proc_macro_span.rs`
- Purpose: build-probe surface exercising unstable `proc_macro::Span`/`Literal::subspan` APIs, with thin wrappers around byte range, start/end, line/column, file paths, join, and subspan.
- Integration: gated by `proc_macro_span`; lets `wrapper.rs` call a known-available shim when the compiler accepted this surface during probing.
- Risks / study notes: it intentionally mirrors unstable compiler API, so breakage risk is high across toolchains; the `RUSTC_BOOTSTRAP` env inclusion in the cache key matters for build reproducibility.

## `sources/bpf-next/rust/proc-macro2/probe/proc_macro_span_file.rs`
- Purpose: narrow probe for the subset of `Span` file-path APIs stabilized in Rust 1.88: `file()` and `local_file()`.
- Integration: used by `wrapper.rs` when `span_locations` and `proc_macro_span_file` are enabled, avoiding the larger unstable probe path.
- Risks / study notes: behavior is toolchain-dependent by design; if this probe is absent, wrapper falls back to placeholder values.

## `sources/bpf-next/rust/proc-macro2/probe/proc_macro_span_location.rs`
- Purpose: narrow probe for stabilized span location APIs `start`, `end`, `line`, and `column`.
- Integration: consumed by `wrapper.rs` for `Span::{start,end}` when location APIs exist but the full unstable span API may not.
- Risks / study notes: wrapper adjusts compiler columns with `saturating_sub(1)` to maintain proc-macro2’s 0-based column contract; that conversion is the key detail to remember.

## `sources/bpf-next/rust/proc-macro2/rcvec.rs`
- Purpose: small persistent-vector utility built on `Rc<Vec<T>>`, with builder/mutable-view/into-iter helpers for cheap cloning and copy-on-write mutation.
- Integration: internal storage primitive for fallback implementations; exposes `RcVec`, `RcVecBuilder`, `RcVecMut`, `RcVecIntoIter` and methods like `make_mut`, `get_mut`, `make_owned`, `take`.
- Risks / study notes: semantics depend on `Rc::make_mut`/`Rc::get_mut`; mutation cost and cloning behavior are non-obvious, so this is worth reading before debugging token-storage performance or aliasing.

## `sources/bpf-next/rust/proc-macro2/wrapper.rs`
- Purpose: runtime bridge between compiler-backed `proc_macro` objects and fallback types, defining dual-representation enums for `TokenStream`, `LexError`, `TokenTreeIter`, `Span`, `Group`, `Ident`, and `Literal`.
- Integration: depends on `detection::inside_proc_macro`, fallback types, probe shims, and public token enums; this is the core implementation behind `lib.rs` whenever `wrap_proc_macro` is active, handling conversions, feature downgrades, and deferred token-stream extension via `DeferredTokenStream`.
- Risks / study notes: correctness relies on never mixing compiler and fallback variants, enforced by `mismatch(line!())` panics; study deferred extension, span fallbacks, `no_literal_*`/`no_source_text` cfgs, and toolchain-dependent placeholder returns (`0..0`, `"<token stream>"`, `None`) when debugging behavior differences.

## `sources/bpf-next/rust/quote/ext.rs`
- Purpose: sealed `TokenStreamExt` trait adding append helpers (`append`, `append_all`, `append_separated`, `append_terminated`) for `proc_macro2::TokenStream`.
- Integration: used by `quote` internals and downstream `ToTokens` impls to emit tokens ergonomically without exposing arbitrary external trait impls.
- Risks / study notes: behavior is intentionally simple and allocation-light; the main study point is that `append_separated` and `append_terminated` encode common repetition patterns used throughout macro codegen.

## `sources/bpf-next/rust/quote/format.rs`
- Purpose: defines `format_ident!` and hidden `format_ident_impl!`, building `proc_macro2::Ident` from `format!`-style syntax plus optional `span = ...` override.
- Integration: relies on `quote::__private::IdentFragmentAdapter`, `mk_ident`, and `Span`; first identifier-like argument donates span unless explicitly overridden.
- Risks / study notes: resulting string must still be a valid identifier and may panic otherwise; raw identifier handling is delegated to runtime helpers, so this macro is more about argument rewriting and span capture than token emission.

## `sources/bpf-next/rust/quote/ident_fragment.rs`
- Purpose: defines `IdentFragment`, the restricted formatting trait used by `format_ident!`, with special handling for `proc_macro2::Ident` to strip `r#` prefixes during formatting.
- Integration: implemented for references, `Cow`, `Ident`, selected primitives (`bool`, `str`, `String`, `char`, unsigned ints); span propagation is optional and feeds identifier hygiene in `format_ident!`.
- Risks / study notes: deliberately narrow trait coverage avoids surprising non-identifier formatting; if formatting support is missing for a type, the right place to extend is this trait, not the macro.

## `sources/bpf-next/rust/quote/lib.rs`
- Purpose: main `quote` crate entry point, reexporting `TokenStreamExt`, `IdentFragment`, `ToTokens`, `spanned`, hidden runtime, and defining the macro system for `quote!`, `quote_spanned!`, interpolation discovery, repetition handling, and token emission.
- Integration: depends on `proc_macro2` types and `runtime.rs`; macro pipeline goes from `quote!` -> context-window macros (`quote_each_token*`) -> interpolation/repetition recognition -> `quote_token*` push helpers.
- Risks / study notes: this is compile-time metaprogramming infrastructure, so correctness and compile-time performance matter more than runtime speed; the non-muncher context-window design is the main algorithmic idea to study, especially for `#(...) *` / `#(...) sep *` repetition handling.

## `sources/bpf-next/rust/quote/runtime.rs`
- Purpose: hidden runtime support for `quote` macros: repetition marker types, iterator-detection traits in `ext`, `RepInterp`, span extraction machinery, token/group/parsing push helpers, respanning logic, punct helper generation, identifier construction, and `IdentFragmentAdapter`.
- Integration: backs nearly every macro emitted from `quote/lib.rs`; depends on `proc_macro2` tokens/groups/spans and `TokenStreamExt`/`ToTokens`.
- Risks / study notes: repetition support is subtle because types may behave either as iterables or as repeated scalar interpolations; `parse_spanned` reparses then recursively respans, so nested group span behavior lives here, not in the macros.

## `sources/bpf-next/rust/quote/spanned.rs`
- Purpose: hidden `Spanned` trait used mainly by `syn`, exposing `__span()` for `Span`, `DelimSpan`, and any `ToTokens` type by joining its emitted token spans.
- Integration: depends on `proc_macro2::extra::DelimSpan`, `Span`, `TokenStream`, and `ToTokens`; `join_spans` collapses a stream to first/last span or `call_site` if empty.
- Risks / study notes: span joining is best-effort and may fail back to the first token if `join` returns `None`; useful for diagnostics, but precision depends on tokenization and span join support.

## `sources/bpf-next/rust/quote/to_tokens.rs`
- Purpose: defines `ToTokens`, the main interpolation trait for `quote!`, plus blanket and concrete impls for references, `Cow`, `Box`, `Rc`, `Option`, primitives, C strings, and proc-macro2 token types.
- Integration: every `quote!` interpolation eventually calls `ToTokens::to_tokens`; primitive impls mostly map to `proc_macro2::Literal` constructors or simple identifiers like `true`/`false`.
- Risks / study notes: numeric impls emit suffixed literals by default, which matters for generated syntax; `TokenStream` has an optimized `into_token_stream` path, and tuple-index-like unsuffixed behavior must be handled by custom wrapper types, not raw `usize`.

## `sources/bpf-next/rust/syn/attr.rs`
- Purpose: models and optionally parses/prints Rust attributes via `Attribute`, `AttrStyle`, `Meta`, `MetaList`, and `MetaNameValue`, with APIs like `path`, `parse_args`, `parse_nested_meta`, `parse_outer`, and `parse_inner`.
- Integration: depends on `proc_macro2::TokenStream`, `Expr`, `Path`, `MacroDelimiter`, parse traits, and optional `quote::ToTokens`; parsing submodule handles outermost-path restrictions, structured meta parsing, and special error reporting, while printing serializes the syntax tree back to tokens.
- Risks / study notes: attributes are syntactically flexible, so `Meta::List.tokens` is intentionally opaque until caller parsing; doc comments are normalized into `#[doc = ...]`, and diagnostics are carefully spanned, making this file important for proc-macro UX.

## `sources/bpf-next/rust/syn/bigint.rs`
- Purpose: tiny decimal big-integer utility for `LitInt::base10_digits()`-style conversions, storing digits little-endian in `Vec<u8>` and supporting `AddAssign<u8>` and `MulAssign<u8>`.
- Integration: independent helper with minimal dependencies (`std::ops`); optimized for repeated multiply-add in small bases up to 16, not for general arithmetic.
- Risks / study notes: invariants are implicit in comments (`increment < 16`, `base <= 16`); `reserve_two_digits` is a targeted capacity trick, so this is specialized numeric plumbing, not a reusable bigint implementation.

## `sources/bpf-next/rust/syn/buffer.rs`
- Purpose: implements `TokenBuffer` and cheap-copy `Cursor` over a stably addressed boxed token entry array, enabling efficient multi-pass traversal without cloning `TokenStream`.
- Integration: depends on `proc_macro2` token types plus `Lifetime`; internal `Entry` encodes groups with matching-end offsets and sentinel `End` markers, and `Cursor` exposes token/group/lifetime traversal, span queries, skipping, and stream reconstruction.
- Risks / study notes: this is the unsafe core of Syn; correctness depends on pointer arithmetic, scope sentinels, and transparent handling of `Delimiter::None`, so it is the first file to inspect for parser cursor bugs or ordering/scope anomalies.

## `sources/bpf-next/rust/syn/classify.rs`
- Purpose: collection of syntax classification helpers for parsing/printing decisions, including expression semicolon/comma requirements, whether a type path is unparameterized at the tail, whether an expression starts with a label, and whether an expression/type/token stream ends with `}`.
- Integration: depends on `Expr`, `Type`, `Path`, `TypeParamBound`, `Punctuated`, and `proc_macro2::TokenTree`; used by higher-level pretty-printing and parser disambiguation logic.
- Risks / study notes: functions encode Rust grammar heuristics via exhaustive AST matches, so new expression/type variants are a maintenance risk; when output formatting changes, this file is a likely culprit.

## `sources/bpf-next/rust/syn/custom_keyword.rs`
- Purpose: macro DSL for defining identifier-like custom keyword token types, plus feature-gated helper macros implementing parse, print, clone/copy, and extra traits.
- Integration: generated types carry only a `span`; parsing uses `buffer::Cursor` and hidden `CustomToken`, printing uses `quote::ToTokens`, and construction accepts any `IntoSpans<Span>` through `__private`.
- Risks / study notes: behavior varies materially by enabled features (`parsing`, `printing`, `clone-impls`, `extra-traits`); this is macro-generated API surface, so debugging custom keyword behavior means expanding the macro mentally into the feature set in use.
