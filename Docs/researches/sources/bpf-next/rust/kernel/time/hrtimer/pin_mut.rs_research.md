# Research: sources/bpf-next/rust/kernel/time/hrtimer/pin_mut.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/time/hrtimer/pin_mut.rs`
Purpose: mutable pinned-reference integration for hrtimers whose callback needs `Pin<&mut T>`. Important symbols: `PinMutHrTimerHandle<'a, T>`, `NonNull<T>` storage plus lifetime `PhantomData`, `UnsafeHrTimerPointer for Pin<&'a mut T>`, and `RawHrTimerCallback for Pin<&'a mut T>`. Integration role: supports intrusive timers in uniquely borrowed stack/local objects with mutable callback access. Risks/study notes: exclusivity is encoded only by the `Pin<&mut T>` start contract and handle lifetime; callback reconstructs `&mut T` from raw pointer, so handle-drop cancellation semantics are central to soundness.
