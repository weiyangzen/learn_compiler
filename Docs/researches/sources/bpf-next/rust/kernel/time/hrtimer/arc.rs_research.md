# Research: sources/bpf-next/rust/kernel/time/hrtimer/arc.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/time/hrtimer/arc.rs`
Purpose: `Arc<T>` integration for intrusive hrtimers. Important symbols: `ArcHrTimerHandle<T>`, its `HrTimerHandle::cancel`/`Drop`, `HrTimerPointer for Arc<T>`, and `RawHrTimerCallback for Arc<T>` producing `ArcBorrow<'_, T>`. Integration role: supports shared-ownership timer objects whose callback borrows the live `Arc` target without transferring ownership into the callback. Risks/study notes: soundness depends on the handle keeping one strong ref alive until cancellation/callback completion; callback reconstructs provenance via `timer_container_of` and assumes the queued timer came from the same `T`.
