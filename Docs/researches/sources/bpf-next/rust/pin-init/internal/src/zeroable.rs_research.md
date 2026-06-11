# Research: sources/bpf-next/rust/pin-init/internal/src/zeroable.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/pin-init/internal/src/zeroable.rs`
Derive implementations for `Zeroable` and conditional `MaybeZeroable`, requiring field-wise `Zeroable` bounds and rejecting enums. It depends on `syn` derive parsing and internal diagnostics; study note is that `MaybeZeroable` encodes conditional availability through generated where-clauses rather than emitting diagnostics.
