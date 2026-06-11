# Research: sources/bpf-next/rust/pin-init/src/alloc.rs

Source group: `group-004169-7204f36161a5`
Grouped report: `Docs/researches/groups/group-004169-7204f36161a5_research.md`

## `sources/bpf-next/rust/pin-init/src/alloc.rs`
Heap-backed in-place initialization support: `InPlaceInit<T>` for `Box<T>` and `Arc<T>`, plus `InPlaceWrite<T>` for `Box<MaybeUninit<T>>`, with feature-sensitive allocation paths. It depends on allocator support, `MaybeUninit`, and the core `Init`/`PinInit` traits; main risks are feature coupling (`allocator_api`) and assumptions that a freshly created `Arc` always has unique mutable access.
