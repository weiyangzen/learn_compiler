# Research: sources/bpf-next/rust/syn/gen/visit_mut.rs

Source group: `group-004175-fd645e395502`
Grouped report: `Docs/researches/groups/group-004175-fd645e395502_research.md`

## `sources/bpf-next/rust/syn/gen/visit_mut.rs`
- Purpose: generated `VisitMut` traversal API for syn ASTs. It provides a trait with overridable `visit_*_mut` hooks plus matching free functions that walk child nodes and mutate in place through `&mut` references.
- Important symbols/configuration: `VisitMut`; helper macros `full!` and `skip!`; extensive `#[cfg(feature = "full")]` / `#[cfg(feature = "derive")]` gating; default no-op hooks `visit_span_mut` and `visit_token_stream_mut`; `visit_ident_mut` preserves identifier text but allows span replacement via `set_span`.
- Dependencies: almost every visible AST type in `crate`, `crate::punctuated::Punctuated` for comma/plus-separated lists, and `proc_macro2::{Ident, Span, TokenStream}`.
- Integration role: this is the mutable visitor backbone for transforms over parsed Rust syntax. Downstream code customizes selected trait methods and inherits default recursion from the generated walkers. Token fields are mostly skipped, while semantic children are recursed into, so this is oriented toward AST rewrites rather than token-preserving edits.
- Risks: it is `@generated`, so manual edits are not durable; feature-gated dispatch uses `full!` with `unreachable!()` in `derive`-only builds, so using the wrong node/feature combination is a hard failure; deep recursive trees can recurse heavily; several literal/token visitors are empty, so mutations of raw literal internals or token streams require explicit overrides.
- Study notes: the pattern is uniform: trait method delegates to free `visit_*_mut`, which matches enum variants or iterates `Punctuated::pairs_mut`; `skip!` marks syntax tokens deliberately excluded from traversal; `Expr::Verbatim`, `Pat::Verbatim`, `Type::Verbatim`, etc. fall back to `visit_token_stream_mut`, which is the main escape hatch for opaque syntax.
