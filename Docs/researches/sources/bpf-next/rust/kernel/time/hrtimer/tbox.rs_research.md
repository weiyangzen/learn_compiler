# Research: sources/bpf-next/rust/kernel/time/hrtimer/tbox.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/time/hrtimer/tbox.rs`
Purpose: `Pin<Box<T, A>>` integration for owned heap-allocated intrusive hrtimers. Important symbols: `BoxHrTimerHandle<T, A>`, `HrTimerPointer for Pin<Box<T, A>>`, and `RawHrTimerCallback for Pin<Box<T, A>>` yielding `Pin<&mut T>`. Integration role: ownership moves from `Pin<Box<_>>` into a raw pointer/handle pair so the timer can outlive the start call while still being freed on handle drop. Risks/study notes: `Box::into_raw`/`from_raw` round-trip is the core invariant; dropping the handle both cancels the timer and deallocates the box, so callback completion before drop return is mandatory.
