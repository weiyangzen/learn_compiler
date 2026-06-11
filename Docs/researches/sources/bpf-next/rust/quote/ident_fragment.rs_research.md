# Research: sources/bpf-next/rust/quote/ident_fragment.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/quote/ident_fragment.rs`
- Purpose: defines `IdentFragment`, the restricted formatting trait used by `format_ident!`, with special handling for `proc_macro2::Ident` to strip `r#` prefixes during formatting.
- Integration: implemented for references, `Cow`, `Ident`, selected primitives (`bool`, `str`, `String`, `char`, unsigned ints); span propagation is optional and feeds identifier hygiene in `format_ident!`.
- Risks / study notes: deliberately narrow trait coverage avoids surprising non-identifier formatting; if formatting support is missing for a type, the right place to extend is this trait, not the macro.
