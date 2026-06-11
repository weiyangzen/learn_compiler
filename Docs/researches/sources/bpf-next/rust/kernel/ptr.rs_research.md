# Research: sources/bpf-next/rust/kernel/ptr.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/ptr.rs`
- Purpose: pointer/alignment utility layer with const-friendly alignment validation and generic size/alignment helpers.
- Important symbols: `Alignment(NonZero<usize>)`, `Alignment::new/new_checked/of/as_usize/as_nonzero/log2/mask`, trait `Alignable` with impls for unsigned ints, trait `KnownSize` for sized and slice DSTs, and `const_align_up`.
- Dependencies/integration: relies on kernel `const_assert!` and re-exports projection machinery from `ptr::projection`; intended as low-level support for allocation, pointer math, and safe-ish raw-pointer abstractions.
- Risks: `Alignment::as_nonzero` uses `unreachable_unchecked()` to preserve the power-of-two invariant for optimization; invariant violations would be UB. `Alignable` on smaller integer types intentionally collapses too-large alignments to `0` on align-down.
- Study notes: this is a local replacement for unstable std alignment APIs. `KnownSize` generalizes `size_of` to DSTs using pointer metadata, which is important for projection code.
