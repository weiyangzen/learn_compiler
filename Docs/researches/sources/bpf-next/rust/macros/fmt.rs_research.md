# Research: sources/bpf-next/rust/macros/fmt.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/macros/fmt.rs`
Transforms a `format_args!`-style invocation so every argument is wrapped in `::kernel::fmt::Adapter`, including inferred named arguments parsed from the first string literal. It depends on `proc_macro2`, `quote_spanned`, and string-level parsing of format syntax; integration-wise it underpins kernel logging macros, with risk that the format-string parser is intentionally lightweight and only activates when the first token is a plain string literal.
