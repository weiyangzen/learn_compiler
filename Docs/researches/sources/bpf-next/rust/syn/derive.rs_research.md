# Research: sources/bpf-next/rust/syn/derive.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/derive.rs`
- Purpose: models the top-level input to `proc_macro_derive` via `DeriveInput` and the tagged `Data` enum with `DataStruct`, `DataEnum`, and `DataUnion`.
- Important symbols: `DeriveInput { attrs, vis, ident, generics, data }`; parsing helpers `data_struct`, `data_enum`, `data_union` encode Rust item-shape rules, especially where-clause placement around tuple structs.
- Dependencies/configuration: depends on `Attribute`, `Fields`, `FieldsNamed`, `Variant`, `Generics`, `Visibility`, `Punctuated`, and tokens; parsing/printing are feature-gated.
- Integration role: this is the main AST entry point used by derive macros; it stitches together generic/item parsing with the lower-level `data.rs` field/variant model.
- Risks: tuple-struct parsing has special where-clause handling before and after parens, so consumers changing grammar nearby must preserve this ordering; `ToTokens` mirrors Rust’s item-specific placement of where clauses and semicolons, making incorrect edits here likely to cause round-trip bugs.
- Study notes: printing chooses the leading keyword from the active `Data` variant rather than storing a separate item-kind field on `DeriveInput`.
