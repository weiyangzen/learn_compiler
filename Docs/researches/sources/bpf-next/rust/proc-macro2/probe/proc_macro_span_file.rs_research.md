# Research: sources/bpf-next/rust/proc-macro2/probe/proc_macro_span_file.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/probe/proc_macro_span_file.rs`
- Purpose: narrow probe for the subset of `Span` file-path APIs stabilized in Rust 1.88: `file()` and `local_file()`.
- Integration: used by `wrapper.rs` when `span_locations` and `proc_macro_span_file` are enabled, avoiding the larger unstable probe path.
- Risks / study notes: behavior is toolchain-dependent by design; if this probe is absent, wrapper falls back to placeholder values.
