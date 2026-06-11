# Research: sources/bpf-next/rust/pin-init/internal/src/pin_data.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/pin-init/internal/src/pin_data.rs`
Implements `#[pin_data]` by validating struct-only input, stripping `#[pin]` markers, replacing `Self` in generics/fields, generating projection types/methods, `HasPinData` support, `Unpin` analysis, and `Drop`/`PinnedDrop` enforcement. It depends on `syn` mutation APIs and internal diagnostics; key risks are named-field assumptions in generated helpers, intentionally tricky trait-conflict-based drop enforcement, and the subtle distinction between structurally pinned and unpinned fields.
