# Research: sources/bpf-next/rust/syn/data.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/data.rs`
- Purpose: defines AST nodes for enum variants and struct/variant fields: `Variant`, `Fields`, `FieldsNamed`, `FieldsUnnamed`, `Field`, plus the `Members` iterator adapter.
- Important symbols: `Fields::{iter, iter_mut, len, is_empty, members}` normalize access across named/unnamed/unit forms; `Members` yields `expr::Member` values, synthesizing tuple-field indexes for unnamed fields.
- Dependencies/configuration: depends on `Attribute`, `Expr`, `Member`, `Ident`, `Punctuated`, `FieldMutability`, `Visibility`, `Type`, and token types; parsing and printing live in feature-gated submodules.
- Integration role: shared structural layer used by derive input parsing and expression/struct literal machinery; `members()` is a bridge from declarations to field access code generation.
- Risks: `Variant::parse` parses and discards visibility into `_visibility`, so visibility is accepted syntactically even though enum variants are not modeled with a stored visibility field here; unnamed-member spans fall back to `Span::call_site()` when both `parsing` and `printing` are not enabled.
- Study notes: non-`full` parsing uses speculative parsing plus `scan_expr`/`verbatim::between` to preserve unsupported discriminants as `Expr::Verbatim` instead of failing eagerly.
