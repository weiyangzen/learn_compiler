# Research: sources/bpf-next/rust/proc-macro2/extra.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/proc-macro2/extra.rs`
Adds proc-macro2-only extras: `invalidate_current_thread_spans()` for long-running span-location workloads and `DelimSpan` for compact open/close/join span handling. It depends on fallback/compiler span representations and feature flags like `span_locations`; risk is limited but includes explicit panic if used from an actual procedural macro in unsupported contexts.
