# Research: sources/bpf-next/rust/pin-init/internal/src/lib.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/pin-init/internal/src/lib.rs`
Proc-macro crate entrypoint for `pin_data`, `pinned_drop`, `Zeroable`, `MaybeZeroable`, `init`, and `pin_init`, routing everything through `DiagCtxt`. Its integration role is purely orchestration; study note is that the macro frontends are deliberately thin and almost all behavior lives in sibling modules.
