# Research: sources/bpf-next/rust/syn/gen/clone.rs

Source group: `group-004172-79b3354b2d98`
Grouped report: `Docs/researches/groups/group-004172-79b3354b2d98_research.md`

## `sources/bpf-next/rust/syn/gen/clone.rs`
Purpose: generated trait-impl surface for `syn` AST nodes, adding `Clone` broadly and `Copy` selectively when the `clone-impls` capability is enabled through feature-gated compilation. The file is explicitly marked `@generated` and suppresses Clippy lints for copy-like clone patterns.

Important symbols/configuration: nearly every visible AST type in `crate` gets a handwritten-style `impl Clone`, usually by field-by-field reconstruction (`Abi`, `ExprBinary`, `ItemFn`, `TypePath`, etc.). Enums clone by variant match (`Expr`, `Item`, `Pat`, `Type`, `Visibility`, `WherePredicate`). Small token-ish enums get `Copy` plus `Clone` returning `*self` (`AttrStyle`, `BinOp`, `RangeLimits`, `TraitBoundModifier`, `UnOp`). Compilation is heavily gated by `#[cfg(feature = "derive")]`, `#[cfg(feature = "full")]`, or `any(feature = "derive", feature = "full")`, with `#[cfg_attr(docsrs, doc(cfg(feature = "clone-impls")))]` exposing docs only when the extension is relevant.

Dependencies/integration role: it depends only on the AST type definitions in `crate`; no external runtime support is needed. This is integration glue between syn’s code generator and the public AST surface, ensuring downstream proc-macro or parser consumers can duplicate syntax trees under the right feature set.

Risks: this file must stay structurally synchronized with the underlying AST definitions; any added field or variant requires regeneration or trait impls become wrong or fail to compile. `unreachable!()` arms in partially gated enums such as `Expr` and `TypeParamBound` assume feature/variant sets remain aligned. Deep clones of large syntax trees are potentially expensive, especially for broad nodes like `File`, `Item`, `Expr`, and `Pat`. `impl Clone for crate::ImplRestriction { match *self {} }` indicates an uninhabited type assumption that would break if the type later gains variants.

Study notes: the file is useful as an inventory of which AST nodes exist behind each feature flag. The recurring pattern is “structural clone for owned tree nodes, `Copy` for trivial discriminants/tokens, exhaustive matches for enums,” which mirrors syn’s internal AST layering.
