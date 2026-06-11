# Research: sources/bpf-next/rust/kernel/sync/locked_by.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/sync/locked_by.rs`
Purpose: lets data be protected by an external lock without embedding the lock around that data. Important symbols: `LockedBy<T, U>`, `new`, `access`, and `access_mut`; dependencies are `Lock<U, B>`, `Backend`, `UnsafeCell`, `build_assert!`, and raw pointer equality. Integration role: ties child/object-local state to an owning lock elsewhere, useful for aggregated structures where multiple objects share one lock. Risks/study notes: correctness depends on stored owner-address identity, not type-level provenance; ZST owners/locks are rejected because instance identity would collapse; owner mismatch is a runtime panic, not a compile-time error.
