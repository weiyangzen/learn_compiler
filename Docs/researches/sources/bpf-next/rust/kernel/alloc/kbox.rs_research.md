# Research: sources/bpf-next/rust/kernel/alloc/kbox.rs

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/kernel/alloc/kbox.rs`
Purpose: Rust kernel `Box` implementation parameterized over allocator, with aliases `KBox`, `VBox`, `KVBox`, pinning support, foreign ownership interop, and vmalloc page iteration.

Important symbols/configuration: `Box<T, A>`, `from_raw`, `into_raw`, `new/new_uninit/pin`, `pin_slice`, `drop_contents`, `into_inner`, `ForeignOwnable` impls, `Drop`, `AsPageIter for VBox<T>`.

Dependencies/integration: Builds on the unsafe `Allocator` trait, `Init`/`PinInit`, page iteration, and kernel-specific ownership traits. Uses `Layout::for_value` for unsized drops and supports coercion via `CoercePointee`.

Risks: This is core memory-safety machinery. Raw-pointer conversions, partial initialization paths, drop/free ordering, ZST handling, and foreign-ownership APIs must all remain correct across allocators and DSTs.

Study notes: The main invariant is that the inner pointer is always non-null and allocator-compatible. `pin_slice` and `ForeignOwnable` are the most subtle parts beyond ordinary `Box` allocation/drop behavior.
