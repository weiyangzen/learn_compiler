# Research: sources/bpf-next/rust/kernel/alloc/allocator.rs

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/kernel/alloc/allocator.rs`
Purpose: Implements concrete Rust kernel allocators `Kmalloc`, `Vmalloc`, and `KVmalloc` on top of C realloc-style helpers.

Important symbols/configuration: `ReallocFunc`, `Kmalloc::aligned_layout`, unsafe `Allocator` impls, `Vmalloc::to_page`, `VmallocPageIter` export, KUnit `test_alignment`.

Dependencies/integration: Depends on C helpers exposed in `bindings` (`krealloc_node_align`, `vrealloc_node_align`, `kvrealloc_node_align`, `vmalloc_to_page`) and on page abstractions. `Kmalloc` alignment derives from `ARCH_KMALLOC_MINALIGN`.

Risks: This file is the trust boundary for Rust heap safety. Zero-size semantics, alignment padding, backend-specific guarantees, and page conversion must remain consistent with C allocator behavior.

Study notes: `ReallocFunc::call` is the core abstraction: every allocator funnels through it. `KVmalloc` deliberately normalizes layout like `Kmalloc` because it may choose that backend.
