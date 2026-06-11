# Research: sources/bpf-next/rust/kernel/alloc.rs

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/kernel/alloc.rs`
Purpose: Top-level Rust kernel allocation API surface, defining flags, NUMA node type, allocator trait, and re-exports of box/vector types.

Important symbols/configuration: `Flags`, `flags::*`, `NumaNode`, unsafe trait `Allocator`, `AllocError`, `dangling_from_layout`. Uses binding constants like `GFP_KERNEL`, `MAX_NUMNODES`, `NUMA_NO_NODE`.

Dependencies/integration: Higher-level allocators/containers (`kbox`, `kvec`) build on this API; low-level implementations live in `alloc/allocator.rs`.

Risks: `Allocator` is unsafe and foundational; wrong implementations break all heap safety. `Flags` is intentionally thin and does not encode context legality.

Study notes: The most important design choice is allocator-as-ZST with static methods, so pointer provenance and behavior are type-level rather than object-level.
