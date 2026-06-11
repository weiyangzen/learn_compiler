# Research: sources/bpf-next/rust/kernel/types.rs

Source group: `group-004168-38099af3c987`
Grouped report: `Docs/researches/groups/group-004168-38099af3c987_research.md`

## `sources/bpf-next/rust/kernel/types.rs`
Purpose: houses core utility types used across the Rust kernel layer. Important symbols: unsafe `ForeignOwnable`, `ScopeGuard`, `Opaque<T>`, `NotThreadSafe`, and `Wrapper<T> for Opaque<T>`; dependencies are `c_void`, `UnsafeCell`, `MaybeUninit`, `PhantomPinned`, and pin-init traits. Integration role: `Opaque<T>` is the standard FFI wrapper for C-owned/mutated state, `ScopeGuard` underpins rollback/relock patterns, and `ForeignOwnable` formalizes Rust<->C ownership handoff. Risks/study notes: `Opaque` explicitly discards normal Rust validity/aliasing assumptions and is `!Sync`; `ForeignOwnable` safety is subtle because only a few operations are permitted on foreign pointers; `NotThreadSafe` is the marker used widely to prevent cross-thread misuse of task-local evidence.
