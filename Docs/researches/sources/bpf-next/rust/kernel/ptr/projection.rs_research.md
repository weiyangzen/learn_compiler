# Research: sources/bpf-next/rust/kernel/ptr/projection.rs

Source group: `group-004166-009ce0a5fc64`
Grouped report: `Docs/researches/groups/group-004166-009ce0a5fc64_research.md`

## `sources/bpf-next/rust/kernel/ptr/projection.rs`
- Purpose: macro and trait infrastructure for safe raw-pointer projection through fields and indexes without requiring the base pointer to refer to normal allocated memory.
- Important symbols: `OutOfBound`, unsafe traits `ProjectIndex<T>` and `ProjectField<const DEREF: bool>`, projection impls for slices/ranges, and the `project_pointer!` / `ptr::project!` macro.
- Dependencies/integration: builds on `KnownSize`, `build_error!`, `MaybeUninit`, and raw-pointer arithmetic. It is designed for use cases like MMIO or other nonstandard address spaces where ordinary references are not valid.
- Risks: this is subtle unsafe infrastructure. Soundness depends on trait impls preserving provenance and bounds, and on the `ProjectField<true>` ambiguity trick correctly blocking projection through custom `Deref` types. Field projection also intentionally checks for unaligned field access by type-checking `&(*ptr).field`.
- Study notes: the macro distinguishes compile-time checked indexing (`[idx]`) from fallible runtime checked indexing (`[idx]?`). The temporary `MaybeUninit` allocation is only for offset computation and should optimize away.
