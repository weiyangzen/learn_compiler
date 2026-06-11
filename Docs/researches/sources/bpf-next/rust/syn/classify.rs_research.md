# Research: sources/bpf-next/rust/syn/classify.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/syn/classify.rs`
- Purpose: collection of syntax classification helpers for parsing/printing decisions, including expression semicolon/comma requirements, whether a type path is unparameterized at the tail, whether an expression starts with a label, and whether an expression/type/token stream ends with `}`.
- Integration: depends on `Expr`, `Type`, `Path`, `TypeParamBound`, `Punctuated`, and `proc_macro2::TokenTree`; used by higher-level pretty-printing and parser disambiguation logic.
- Risks / study notes: functions encode Rust grammar heuristics via exhaustive AST matches, so new expression/type variants are a maintenance risk; when output formatting changes, this file is a likely culprit.
