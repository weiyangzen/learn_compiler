# Research: sources/bpf-next/rust/kernel/sync/completion.rs

Source group: `group-004167-dddd0d7de89f`
Grouped report: `Docs/researches/groups/group-004167-dddd0d7de89f_research.md`

## `sources/bpf-next/rust/kernel/sync/completion.rs`
- Purpose: pinned wrapper around `struct completion` for one-to-many task notification.
- Important symbols: `Completion::new`, `complete_all`, `wait_for_completion`; type stores `Opaque<bindings::completion>`.
- Integration/risk/study notes: direct binding to kernel completion primitives, intended for task/workqueue synchronization. API surface here is intentionally small: only init, wake-all, and blocking wait are exposed in this excerpt.
