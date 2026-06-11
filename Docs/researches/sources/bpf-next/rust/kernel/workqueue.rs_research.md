# Research: sources/bpf-next/rust/kernel/workqueue.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/workqueue.rs`
Purpose: wraps kernel workqueues and provides both raw and safe typed work-item abstractions, including delayed work. Important symbols: `Queue`, `RawWorkItem`, `RawDelayedWorkItem`, `WorkItemPointer`, `WorkItem`, `Work<T, ID>`, `DelayedWork<T, ID>`, `HasWork`, `HasDelayedWork`, macros `new_work!`, `new_delayed_work!`, `impl_has_work!`, `impl_has_delayed_work!`, and enqueue support for `Arc<T>`, `Pin<KBox<T>>`, and `ARef<T>`; dependencies are workqueue bindings, `Opaque`, `LockClassKey`, refcounted pointer types, pin-init, and `container_of!`. Integration role: central async execution substrate for Rust kernel code, including closure spawning and delayed scheduling onto standard system workqueues. Risks/study notes: soundness rests on raw-pointer lifetime guarantees across enqueue, callback execution, and handle ownership transfer; the `ID` const generic is the compile-time selector for multiple work fields; some safety comments remain `TODO` for `Pin<KBox<T>>`, so those paths merit extra audit.
