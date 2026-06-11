# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_allocator.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_allocator.c`
- Purpose: generic allocation utilities for mthca resource IDs, sparse pointer arrays, and DMA-backed queue buffers registered as MRs.
- Important symbols: `mthca_alloc()` / `mthca_free()` bitmap allocator, `mthca_array_*()` lazy page-backed pointer array, `mthca_buf_alloc()` / `mthca_buf_free()` for direct vs paged coherent buffers plus MR registration.
- Dependencies: `mthca_dev.h`, kernel bitmap/slab/DMA APIs, and `mthca_mr_alloc_phys()` / `mthca_free_mr()`.
- Integration role: foundational infrastructure used by CQ/QP/EQ/AV and other tables to manage IDs and hardware-visible buffers.
- Risks: `mthca_alloc_init()` requires `num` to be a power of two; `mthca_array_clear()` logs negative refcounts after the fact; buffer allocation has multi-step unwind paths across DMA pages and MR creation.
- Study notes: the ID allocator mixes a bitmap index with `alloc->top` to vary the returned high bits, presumably spreading object numbers instead of strictly reusing low IDs.
