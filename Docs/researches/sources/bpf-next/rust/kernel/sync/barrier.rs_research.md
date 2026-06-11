# Research: sources/bpf-next/rust/kernel/sync/barrier.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/sync/barrier.rs`
- Purpose: exposes compiler and SMP memory barriers with Linux semantics.
- Important symbols: internal `barrier()`, public `smp_mb`, `smp_wmb`, `smp_rmb`.
- Integration/risk/study notes: `cfg!(CONFIG_SMP)` selects between true hardware barriers and compiler-only barriers on UP builds. This is a thin wrapper layer, but ordering assumptions elsewhere depend on using these rather than Rust/std primitives.
