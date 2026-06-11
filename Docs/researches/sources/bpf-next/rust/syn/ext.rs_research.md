# Research: sources/bpf-next/rust/syn/ext.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/ext.rs`
- Purpose: sealed extension trait layer for foreign types, currently adding Syn-specific identifier parsing behavior to `proc_macro2::Ident`.
- Important symbols: `IdentExt::parse_any`, `IdentExt::peek_any`, and `IdentExt::unraw`; hidden `private::PeekFn` and `private::IdentAny` back the `Peek`/`CustomToken` integration.
- Dependencies/configuration: uses `Cursor`, `ParseStream`, `Peek`, `lookahead::Sealed`, `token::CustomToken`, and `proc_macro2::Ident`.
- Integration role: supports parsers that allow keywords in identifier position, such as macro DSLs and some internal grammar branches in `expr.rs` and `data.rs`.
- Risks: `parse_any` accepts keywords by design, so callers must use it only in grammars where that is intended; `unraw()` only strips an `r#` prefix and otherwise preserves the original span/name.
- Study notes: the trait is sealed, so downstream crates can use but not implement it, keeping peek semantics under Syn’s control.
