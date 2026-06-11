# Research: sources/bpf-next/rust/quote/runtime.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/quote/runtime.rs`
- Purpose: hidden runtime support for `quote` macros: repetition marker types, iterator-detection traits in `ext`, `RepInterp`, span extraction machinery, token/group/parsing push helpers, respanning logic, punct helper generation, identifier construction, and `IdentFragmentAdapter`.
- Integration: backs nearly every macro emitted from `quote/lib.rs`; depends on `proc_macro2` tokens/groups/spans and `TokenStreamExt`/`ToTokens`.
- Risks / study notes: repetition support is subtle because types may behave either as iterables or as repeated scalar interpolations; `parse_spanned` reparses then recursively respans, so nested group span behavior lives here, not in the macros.
