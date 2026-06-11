# Research: sources/bpf-next/rust/kernel/sync/atomic/ordering.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/sync/atomic/ordering.rs`
- Purpose: type-level memory ordering markers matching LKMM, used as generic parameters instead of runtime enums.
- Important symbols: `Relaxed`, `Acquire`, `Release`, `Full`, internal `OrderingType`, and trait families `Ordering`, `AcquireOrRelaxed`, `ReleaseOrRelaxed`.
- Integration/risk/study notes: this file carries the API contract for which operations accept which orderings; misuse is prevented at compile time by trait bounds. Semantics are Linux-kernel, not Rust std atomic semantics.
