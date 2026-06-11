# Research: sources/bpf-next/rust/kernel/gpu/buddy.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/gpu/buddy.rs`
- Purpose: safe-ish Rust façade over the kernel GPU buddy allocator, including allocator creation, synchronized allocation/free, and typed block iteration.
- Important symbols: `GpuBuddyAllocMode`, `GpuBuddyAllocFlags`/`GpuBuddyAllocFlag` via `impl_flags!`; `GpuBuddyParams`; `GpuBuddy`, `AllocatedBlocks`, `AllocatedBlock`; pinned `GpuBuddyInner`.
- Dependencies/integration: wraps `gpu_buddy_init/alloc_blocks/free_list/fini`; uses `Arc`, pinned init, `Mutex`, and C intrusive lists via `interop::list::CListHead`/`clist_create!`.
- Risks/study notes: synchronization is manual and essential because frees happen in `Drop`; range-mode rejects empty ranges; lifetime of iterated blocks is tied to `AllocatedBlocks`; base offset is applied only in the Rust view, while raw C offsets remain allocator-relative.
