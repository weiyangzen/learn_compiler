# Research: sources/bpf-next/block/blk-mq-dma.c

Source group: `group-000963-b9f1617fb4a2`
Grouped report: `Docs/researches/groups/group-000963-b9f1617fb4a2_research.md`

## `sources/bpf-next/block/blk-mq-dma.c`
- Purpose: blk-mq DMA/scatterlist mapping iterators for request payload and integrity payload, including P2PDMA and IOVA-based mapping.
- Important symbols: `struct blk_map_iter`, `struct blk_dma_iter`, `blk_rq_dma_map_iter_start()`, `blk_rq_dma_map_iter_next()`, `__blk_rq_map_sg()`, and integrity counterparts.
- Iteration model: `blk_map_iter_next()` walks bvecs across chained bios, coalescing physically mergeable adjacent segments up to `get_max_segment_size()`. `blk_rq_map_iter_init()` also handles `RQF_SPECIAL_PAYLOAD`.
- DMA mapping: first segment decides P2P mode via `pci_p2pdma_state()`. If allowed and gap/alignment permit, the code tries IOVA allocation + `dma_iova_link()/sync()`, otherwise it falls back to per-segment `dma_map_phys()`.
- Scatterlist export: `__blk_rq_map_sg()` and `blk_rq_map_integrity_sg()` convert the iterator stream into SG entries, reusing `blk_next_sg()` to avoid premature termination bits.
- Integration role: this is the bridge between request bio layout and driver-facing DMA/SG submission.
- Risks: partial IOVA-link failures must unwind through `dma_iova_destroy()`. Mapping mode depends on physical-gap constraints and P2P state; a request can start in P2P bus-address mode and bypass normal DMA unmap expectations.
- Study notes: the file’s core abstraction is “iterate physical vectors once, then choose DMA or SG materialization on top”.
