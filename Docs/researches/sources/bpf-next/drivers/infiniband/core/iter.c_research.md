# Research: sources/bpf-next/drivers/infiniband/core/iter.c

Source group: `group-001966-cf0772dac51c`
Grouped report: `Docs/researches/groups/group-001966-cf0772dac51c_research.md`

## `sources/bpf-next/drivers/infiniband/core/iter.c`
- Purpose: scatterlist block iterator for RDMA DMA blocks.
- Important symbols/configuration: `__rdma_block_iter_start()` zeroes the iterator, stores SG state, and derives `__pg_bit` from caller-supplied `pgsz`; `__rdma_block_iter_next()` advances to the next DMA block boundary and updates `__dma_addr` / SG cursor state.
- Dependencies: SG DMA helpers (`sg_dma_address`, `sg_dma_len`, `sg_next`), exported via `<rdma/iter.h>`.
- Integration role: utility for drivers/core code that need to walk DMA-mapped SGs in fixed-size blocks without open-coding segment-crossing logic.
- Risks: caller must supply a valid nonzero block size and a DMA-mapped SG list; there is no internal validation that `pgsz` is power-of-two.
- Study notes: the iterator does not return data payload, only cursor progress and current DMA base. The loop consumes whole SG fragments until the current block span is satisfied.
