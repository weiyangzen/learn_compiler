# Research: sources/bpf-next/rust/syn/custom_keyword.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/syn/custom_keyword.rs`
- Purpose: macro DSL for defining identifier-like custom keyword token types, plus feature-gated helper macros implementing parse, print, clone/copy, and extra traits.
- Integration: generated types carry only a `span`; parsing uses `buffer::Cursor` and hidden `CustomToken`, printing uses `quote::ToTokens`, and construction accepts any `IntoSpans<Span>` through `__private`.
- Risks / study notes: behavior varies materially by enabled features (`parsing`, `printing`, `clone-impls`, `extra-traits`); this is macro-generated API surface, so debugging custom keyword behavior means expanding the macro mentally into the feature set in use.
