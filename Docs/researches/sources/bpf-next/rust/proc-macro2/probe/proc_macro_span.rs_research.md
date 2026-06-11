# Research: sources/bpf-next/rust/proc-macro2/probe/proc_macro_span.rs

Source group: `group-004170-b9da32e95c46`
Grouped report: `Docs/researches/groups/group-004170-b9da32e95c46_research.md`

## `sources/bpf-next/rust/proc-macro2/probe/proc_macro_span.rs`
- Purpose: build-probe surface exercising unstable `proc_macro::Span`/`Literal::subspan` APIs, with thin wrappers around byte range, start/end, line/column, file paths, join, and subspan.
- Integration: gated by `proc_macro_span`; lets `wrapper.rs` call a known-available shim when the compiler accepted this surface during probing.
- Risks / study notes: it intentionally mirrors unstable compiler API, so breakage risk is high across toolchains; the `RUSTC_BOOTSTRAP` env inclusion in the cache key matters for build reproducibility.
