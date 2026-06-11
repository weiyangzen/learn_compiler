# Research: sources/bpf-next/rust/helpers/slab.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/slab.c`
Purpose: Exposes aligned realloc variants for kmalloc/kvmalloc families.

Important symbols/configuration: `rust_helper_krealloc_node_align`, `rust_helper_kvrealloc_node_align`.

Dependencies/integration: These are the C functions used by Rust allocator implementations in `kernel/alloc/allocator.rs`.

Risks: Alignment/size/node semantics directly affect Rust heap object correctness. These are central ABI points between Rust allocators and C mm.

Study notes: Important to read alongside `allocator.rs`, not in isolation.
