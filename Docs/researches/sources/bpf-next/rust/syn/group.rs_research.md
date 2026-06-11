# Research: sources/bpf-next/rust/syn/group.rs

Source group: `group-004175-fd645e395502`
Grouped report: `Docs/researches/groups/group-004175-fd645e395502_research.md`

## `sources/bpf-next/rust/syn/group.rs`
- Purpose: internal delimiter parsing support and the exported `parenthesized!`, `braced!`, and `bracketed!` parsing macros.
- Important symbols/configuration: hidden wrapper structs `Parens`, `Braces`, `Brackets`, and feature-gated `Group`; `parse_parens`, `parse_braces`, `parse_brackets`, `parse_group`; shared `parse_delimited` over `proc_macro2::Delimiter`.
- Dependencies: `ParseBuffer`, `crate::parse` internals (`advance_step_cursor`, `get_unexpected`, `new_parse_buffer`), `crate::token`, and `proc_macro2::{Delimiter, extra::DelimSpan}`.
- Integration role: this is the low-level bridge that turns a delimited token tree into a nested `ParseBuffer` while preserving delimiter tokens/spans. The public macros are the ergonomic entry point used throughout syn parsers to bind inner content and delimiter tokens in one expression.
- Risks: not public API despite macro exposure around it, so internal shape is intentionally unstable; error messages are coarse (`expected parentheses`, etc.); `parse_group` only exists for `full`/`derive`, so invisible-group parsing support is configuration-dependent.
- Study notes: `parse_delimited` uses `input.step` and `cursor.group(delimiter)` to atomically consume one delimited group; the returned nested buffer carries the close-span scope and inherited “unexpected token” tracking, which helps downstream parsers produce context-aware errors.
