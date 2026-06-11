# Research: sources/bpf-next/rust/syn/mac.rs

Source group: `group-004176-14ada6b995c3`
Grouped report: `Docs/researches/groups/group-004176-14ada6b995c3_research.md`

## `sources/bpf-next/rust/syn/mac.rs`
- Purpose: defines macro invocation AST and delimiter handling, plus helpers for parsing a macro body as nested syntax.
- Important symbols: `Macro { path, bang_token, delimiter, tokens }` and `MacroDelimiter::{Paren, Brace, Bracket}`; `Macro::parse_body` / `parse_body_with`; `parse_delimiter`.
- Parsing behavior: `parse_delimiter` requires an actual grouped token tree and rejects `Delimiter::None`; `Parse for Macro` uses `Path::parse_mod_style`, then `!`, then captures the grouped token stream without inspecting it.
- Printing behavior: `MacroDelimiter::surround` reconstructs the original delimiter kind/span around the stored inner `TokenStream`; `Macro` printing uses module-style path printing.
- Dependencies: tied to `Path`, token wrapper types `Paren/Brace/Bracket`, `proc_macro2::{TokenStream, TokenTree, Delimiter, extra::DelimSpan}`, `parse::parse_scoped`, and `quote`.
- Integration role: reused in item parsing (`ItemMacro`, macro forms inside traits/impls/extern blocks) and in consumers that need to parse macro bodies after identifying the macro path.
- Risks: `parse_body_with` only scopes diagnostics to the closing delimiter span and does not understand macro-specific grammars by itself; callers must provide the right parser. `Delimiter::None` groups are intentionally unsupported here.
- Study notes: this file is intentionally narrow; most complexity around where macros may appear lives in `item.rs`, while this file focuses on representing and reparsing the `foo!(...)` shape itself.
