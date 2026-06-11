# Research: sources/bpf-next/rust/proc-macro2/location.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/location.rs`
- Purpose: defines `LineColumn { line, column }` for span start/end reporting under `span-locations`; implements total ordering by line then column.
- Integration: used by `Span::{start,end}` in `lib.rs`/`wrapper.rs`; only compiled when location support is enabled.
- Risks / study notes: semantics are explicit but easy to misuse (`line` is 1-based, `column` is 0-based UTF-8 character index); this is a minimal value type, so most behavior questions belong upstream in span providers.
