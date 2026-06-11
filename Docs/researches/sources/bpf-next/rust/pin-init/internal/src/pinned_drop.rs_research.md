# Research: sources/bpf-next/rust/pin-init/internal/src/pinned_drop.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/pin-init/internal/src/pinned_drop.rs`
Rewrites a `PinnedDrop` impl into `unsafe impl ::pin_init::PinnedDrop` and injects the hidden `OnlyCallFromDrop` token parameter into the `drop` method. It integrates as the safety gate for pinned destructors; main risk is its strict path-shape validation and narrow transformation logic around methods named `drop`.
