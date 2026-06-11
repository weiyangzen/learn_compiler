# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/include/libarena/buddy.h

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/include/libarena/buddy.h`
Declares the arena buddy allocator’s public types and constants. Key configuration is `BUDDY_MIN_ALLOC_SHIFT`, `BUDDY_CHUNK_NUM_ORDERS`, `BUDDY_CHUNK_BYTES`, header offset/alignment constants, and the main structs `buddy_header`, `buddy_chunk`, and `buddy` with embedded `arena_spinlock_t`. Integration role is to define ABI/layout shared by allocator implementation, ASAN tests, and userspace-facing wrappers. Risks center on layout-sensitive constants: chunk size, header placement, and order metadata are baked into allocator logic and ASAN assumptions.
