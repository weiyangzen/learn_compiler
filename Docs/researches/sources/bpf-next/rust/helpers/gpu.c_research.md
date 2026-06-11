# Research: sources/bpf-next/rust/helpers/gpu.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/gpu.c`
Purpose: Optional GPU buddy allocator helpers.

Important symbols/configuration: `rust_helper_gpu_buddy_block_offset`, `rust_helper_gpu_buddy_block_order` under `CONFIG_GPU_BUDDY`.

Dependencies/integration: Supports Rust GPU code where buddy allocator internals matter.

Risks: Helpers expose allocator internals, so Rust wrappers must still maintain allocator invariants externally.

Study notes: Pairs with constant exposure in `bindings_helper.h`.
