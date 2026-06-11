# Research: sources/bpf-next/samples/rust/rust_print_main.rs

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/rust_print_main.rs`
- Purpose / key symbols: Rust sample for logging/formatting macros; exercises all printk levels, `pr_cont!`, `Arc`/`UniqueArc` formatting, `dbg!`, trait-object display, pretty debug formatting, and a declared tracepoint `trace_rust_sample_loaded`.
- Dependencies / integration / risks / study notes: depends on Rust sync/formatting support plus the external tracepoint definitions emitted by `rust_print_events.c`; integration role is language-surface demonstration rather than driver behavior; study note is that the nested `trace` module shows the Rust-side declaration/call pattern for tracepoints.
