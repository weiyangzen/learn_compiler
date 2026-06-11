# Research: sources/bpf-next/rust/proc-macro2/detection.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/proc-macro2/detection.rs`
Runtime detection of whether compiler `proc_macro` APIs are usable, caching the result in `WORKS`/`INIT` and falling back to a panic-hook-based probe when `proc_macro::is_available()` is unavailable. It integrates as environment selection for proc-macro2 internals; the documented race around temporary panic-hook replacement is the key risk.
