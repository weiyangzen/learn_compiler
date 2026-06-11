# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mem.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mem.c`
- Purpose: thin DMA allocation/free wrapper for DELTA hardware-visible buffers.
- Important symbols: `hw_alloc()` and `hw_free()`, storing `size/paddr/vaddr/name/attrs` in `struct delta_buf`.
- Dependencies: uses `delta.h` for context/error counters and Linux DMA API.
- Integration role: shared by IPC and likely other decoder-side allocations outside this subset.
- Risks: no NULL-guard in `hw_free()`; uses `DMA_ATTR_WRITE_COMBINE`, which is appropriate for shared DMA but worth tracking if firmware expects cache-coherent semantics.
- Study notes: error accounting increments `ctx->sys_errors`, which later feeds debug summaries.
