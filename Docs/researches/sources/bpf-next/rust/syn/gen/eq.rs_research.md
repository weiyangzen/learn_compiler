# Research: sources/bpf-next/rust/syn/gen/eq.rs

Source group: `group-004173-e5aa10372eb7`
Grouped report: `Docs/researches/groups/group-004173-e5aa10372eb7_research.md`

## `sources/bpf-next/rust/syn/gen/eq.rs`

- Purpose: generated `Eq`/`PartialEq` implementations for a large portion of `syn` AST node types. It provides structural equality for syntax nodes, gated by `derive`/`full` features and documented as part of the `extra-traits` surface.
- Important symbols/configuration: pervasive `#[cfg(feature = "...")]` and `#[cfg_attr(docsrs, doc(cfg(...)))]` gates determine which AST families get equality support. `TokenStreamHelper` is imported only when needed and is used to compare `proc_macro2::TokenStream`-backed `Verbatim` cases and macro/meta token payloads.
- Equality behavior: most impls are field-by-field structural comparisons, but punctuation/token wrapper fields are often ignored when the enum variant alone is enough (`BinOp`, `UnOp`, `RangeLimits`, `MacroDelimiter`, visibility-style enums, etc.). Some nodes intentionally collapse to semantic-ish equality, for example `Abi`/`Label` compare only `name`, `Attribute` ignores bracket/pound tokens, `LitBool` compares only `value`, and `Lit::Verbatim` compares `to_string()` output instead of token identity.
- Dependencies/integration role: this file depends on the AST type definitions elsewhere in `crate`, plus `crate::tt::TokenStreamHelper`. It is part of the codegen layer that equips the parser AST with trait support needed by tests, deduping, snapshot comparisons, and downstream tooling that wants AST equality without hand-written impls.
- Risks: equality is not full token-preserving identity. Span/cosmetic punctuation differences are usually discarded, and `Verbatim` token equality is normalized through helper/string conversion, which can hide lexical distinctions. Because the file is generated, manual fixes here would be overwritten; changes must come from the code generator or source AST metadata.
- Study notes: useful entry points are the enum-heavy impls (`Expr`, `Item`, `Type`, `Pat`) because they show the AST taxonomy and which variants exist under each feature flag. The unreachable-style `ImplRestriction` equality (`match *self {}`) signals an uninhabited or currently impossible node shape in this generated model.
