# Research: sources/bpf-next/rust/proc-macro2/probe/proc_macro_span_location.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/probe/proc_macro_span_location.rs`
- Purpose: narrow probe for stabilized span location APIs `start`, `end`, `line`, and `column`.
- Integration: consumed by `wrapper.rs` for `Span::{start,end}` when location APIs exist but the full unstable span API may not.
- Risks / study notes: wrapper adjusts compiler columns with `saturating_sub(1)` to maintain proc-macro2’s 0-based column contract; that conversion is the key detail to remember.
