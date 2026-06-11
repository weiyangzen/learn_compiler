# Research: sources/bpf-next/tools/testing/selftests/bpf/libarena/src/buddy.bpf.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/libarena/src/buddy.bpf.c`
Full arena-based buddy allocator implementation. Key pieces are arena virtual-address reservation, per-chunk metadata/order bookkeeping (`idx_set_allocated`, `idx_set_order`, `idx_to_header`), chunk provisioning via `buddy_chunk_get()`, allocation path (`buddy_chunk_alloc`, `buddy_alloc_internal`), and free/coalescing path (`buddy_free_unlocked`). Dependencies are libarena common/ASAN/buddy/spinlock APIs and arena page allocation/reservation kfuncs. Major risks are heavy reliance on precise metadata layout, subtle ASAN poison transitions for headers/padding, lock ordering around chunk creation, and limited recovery on internal corruption (many error paths just emit diagnostics and leak).
