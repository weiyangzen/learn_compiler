# Research: sources/bpf-next/include/rdma/iter.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/iter.h`
- Purpose: iterator API for walking DMA-mapped scatterlists or `ib_umem` in page-aligned contiguous blocks suitable for hardware page sizes.
- Important symbols: `struct ib_block_iter`, `__rdma_block_iter_start`, `__rdma_block_iter_next`, `rdma_block_iter_dma_address`, `rdma_for_each_block`, and `rdma_umem_for_each_dma_block`.
- Dependencies: `linux/scatterlist.h` and `rdma/ib_umem.h`; the `umem` helpers rely on `ib_umem_offset()` and `ib_umem_num_dma_blocks()`.
- Integration role: provides common iteration logic for memory-registration and page-list building code, especially when hardware wants aligned DMA blocks rather than raw SG entries.
- Risks: callers must pass a valid `pgsz` and understand that iteration is over aligned DMA blocks, not original SG fragments. The `umem` iterator depends on offset rounding and block-count bookkeeping being consistent.
- Study notes: the important distinction is between raw SG iteration and block iteration after alignment/merging. `__sg_advance` and `__sg_numblocks` are the state fields to watch.
