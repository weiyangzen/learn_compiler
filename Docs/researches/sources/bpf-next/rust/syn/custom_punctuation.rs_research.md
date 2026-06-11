# Research: sources/bpf-next/rust/syn/custom_punctuation.rs

Source group: `group-004171-80527f97865f`
Grouped report: `Docs/researches/groups/group-004171-80527f97865f_research.md`

## `sources/bpf-next/rust/syn/custom_punctuation.rs`
- Purpose: macro-based generator for custom multi-character punctuation tokens in Syn ASTs, with a public `custom_punctuation!` entry point and several hidden helper macros.
- Important symbols: `custom_punctuation!` creates a struct with `spans`, a constructor-like function of the same name, and conditionally installs parsing, printing, clone/copy, and extra trait impls. `custom_punctuation_repr!` computes `[Span; N]`; `custom_punctuation_len!` validates allowed punct forms and length; `stringify_punct!` builds the textual token sequence.
- Dependencies/configuration: heavily feature-gated by `parsing`, `printing`, `clone-impls`, and `extra-traits`; relies on `$crate::__private` reexports such as `IntoSpans`, `Span`, `ToTokens`, `parse_punct`, `print_punct`, `CustomToken`.
- Integration role: this is infrastructure for user-defined token types that behave like built-in punctuation in peek/parse/quote flows, preserving one span per character/token fragment for better diagnostics and reprinting.
- Risks: trait impls under `extra-traits` deliberately ignore span data (`PartialEq` always true, `Hash` no-op), so equality is token-kind only; unsupported punctuation silently counts as zero in lenient mode and hard-errors only in strict validation sites.
- Study notes: the constructor function name intentionally matches the generated type name; the `const _: () = { ... }` block is used to attach impls without exporting extra items.
