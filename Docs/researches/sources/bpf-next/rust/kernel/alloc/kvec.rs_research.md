# Research: sources/bpf-next/rust/kernel/alloc/kvec.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/alloc/kvec.rs`
Purpose: kernel-owned `Vec<T, A>` for Rust with allocator parameterization (`Kmalloc`, `Vmalloc`, `KVmalloc`), plus `kvec!` macro and aliases `KVec`, `VVec`, `KVVec`. Core state is `ptr: NonNull<T>`, `layout: ArrayLayout<T>`, `len`, with explicit invariants for ZSTs, capacity, and allocator provenance.
Important symbols: allocation/growth via `reserve`, raw reconstruction via `from_raw_parts`/`into_raw_parts`, mutation helpers `inc_len`/`dec_len`, iterator types `IntoIter` and `DrainAll`, slice trait impls, and a temporary `KVVec::shrink_to` specialized path that distinguishes kmalloc-backed vs vmalloc-backed allocations and deep-copies vmalloc data when page savings justify it.
Dependencies/integration: relies on allocator traits and `ArrayLayout`, uses page APIs for `VVec` page iteration and `KVVec::shrink_to`, and exposes behavior through trait impls so the type can substitute for slices in much of the kernel Rust surface. KUnit tests cover `retain` exhaustively and multiple `shrink_to` scenarios.
Risks/study notes: this file is dominated by unsafe length/pointer manipulation, so the key study path is preserving initialization and ownership around `ptr::copy`, `ptr::read`, `dec_len`, and iterator/drop behavior. `retain` is order-destroying because it uses `swap`, `reserve` doubles capacity and rejects ZST growth, and `IntoIter::collect` is a kernel-specific replacement for `FromIterator` because allocation errors/flags must remain explicit.
